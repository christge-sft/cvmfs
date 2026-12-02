# Threading: One `open()` Through the Client

This page follows a single `open()` call through the `cvmfs2` client threads.
It shows which thread does what and how work is handed from one thread to
another. The numbers come from a [uftrace](61-profiling-with-uftrace.md)
recording of opening `/good/1` in the `test.cern.ch` repository.

**Summary**

| Case | Time in the FUSE handler | Threads involved |
|--|--:|--|
| Cold open (object not in the cache) | 3.66 ms | fuse worker, download thread, curl resolver, cache manager |
| Warm open (object in the cache) | 0.27 ms | fuse worker (+ cache manager, after the reply) |
| Close | 0.06 ms | fuse worker |

During a cold open the fuse worker is blocked for about 70% of the handler time.
It waits while the download thread resolves the host, connects and fetches the
object. A warm open runs on one thread and never blocks.

![Time in the FUSE handler for a cold open, a warm open and a close](img/threading-handler-time.svg)

*Time in the FUSE handler, drawn to one scale. Solid is time on the CPU, pale is
time the handler thread is blocked.*

> **_NOTE_** &nbsp;
> The client was built with `-O0 -g -pg` and traced, so all durations are
> inflated. Compare them with each other, not with production numbers. See
> [Limitations of this trace](#limitations-of-this-trace).


## Threads

| Thread | Entry point | What it does here |
|--|--|--|
| **fuse worker** | libfuse worker loop → `loader::stub_open` → `cvmfs::cvmfs_open` (`cvmfs/cvmfs.cc`) | Handles the FUSE request: inode/path lookups, catalog query, cache lookup, cache transaction, reply |
| **download thread** | `DownloadManager::MainDownload` (`cvmfs/network/download.cc`) | Sleeps in `poll()` on its pipes; drives libcurl for each queued `JobInfo` |
| **curl resolver** | created by libcurl (`pthread_create`) | Runs `getaddrinfo()` for the host, one thread per lookup |
| **cache manager** | `PosixQuotaManager::MainCommandServer` (`cvmfs/quota_posix.cc`) | Reads LRU commands (insert, touch, …) from `pipe_lru_` and buffers them |

The cache manager is a thread of `cvmfs2` here only because the trace used
`CVMFS_SHARED_CACHE=no`. By default it runs in a separate process, with the same
pipe protocol.


## Cold open

The object is not in the cache, so the fuse worker has to have it downloaded.

![Timeline of the cold open across the cvmfs2 threads](img/threading-cold-open.svg)

*The cold open, to scale. Each lane is one thread on a shared microsecond axis.
Solid bars are time on the CPU, pale bars are time blocked in a system call or
on a condition variable. Numbered arrows are the [handoffs](#handoffs). Open the
SVG on its own to get the function and duration of each bar on hover.*

### Fuse worker: lookup and cache miss (0 – 0.92 ms)

1. `read(/dev/fuse)` returns a `FUSE_OPEN` request. libfuse calls
   `loader::stub_open`, which enters the loader fence and calls
   `cvmfs::cvmfs_open`.
2. `cvmfs_open` sets the client context (uid, gid, pid) and enters the remount
   fence.
3. `GetPathForInode` (65 µs): `lru::PathCache` misses; the inode tracker
   resolves inode 261 to `/good/1`.
4. `GetDirentForInode` (309 µs): `lru::InodeCache` misses;
   `AbstractCatalogManager::LookupPath` runs one SQLite query
   (245 µs, of which `sqlite3_step` is 102 µs).
5. Dirent checks (not chunked, not direct I/O, not external),
   `PageCacheTracker::Open`, and the cache label are built.
6. `Fetcher::Fetch` (`cvmfs/fetch.cc`):
   - `OpenSelect` → `PosixCacheManager::Open`: `open64("./78/92cc48…")` returns
     -1, a cache miss.
   - `GetTls`: the first fetch on this thread creates its `JobInfo` and a pipe.
   - `OpenSelect` again, under `lock_queues_download_`: still a miss, so this
     thread becomes the downloader of the hash and registers it in
     `queues_download_`. Other threads that want the same object wait on it.
   - `PosixCacheManager::StartTxn`: `mkstemp64("./txn/fetchXXXXXX")` creates the
     transaction file.
   - `DownloadManager::Fetch`: creates the result pipe and the data tube, then
     writes the 8-byte `JobInfo` pointer to `pipe_jobs_` (handoff 2).

### Fuse worker blocked (0.92 – 3.39 ms)

The fuse worker sits in `Tube::PopFront` for 2.47 ms until the first data chunk
arrives. Meanwhile the download thread does the transfer:

1. `poll()` returns because `pipe_jobs_` is readable; `Pipe::Read` gets the
   `JobInfo` pointer.
2. `AcquireCurlHandle` (96 µs): `curl_easy_init`, because this is the first
   transfer on the thread.
3. `InitializeRequest` (headers, `inflateInit_`, `nettle_sha1_init`) and
   `SetUrlOptions` (199 µs: `ChooseProxyUnlocked`, `EscapeUrl`).
4. `curl_multi_add_handle`, then `curl_multi_socket_action` (384 µs): libcurl
   parses the URL, creates a socketpair and starts its resolver thread
   (`pthread_create`, 204 µs; handoff 3).
5. The curl resolver runs `getaddrinfo("localhost", "80")` (139 µs) and wakes the
   download thread with `send()` on the socketpair (handoff 4).
6. `curl_multi_socket_action` (410 µs): joins the resolver, opens a socket,
   `connect()` (118 µs, non-blocking), sends the HTTP GET (handoff 5).
7. `poll()` for 546 µs while the web server answers (handoff 6).
8. `CallbackCurlHeader` ×11 (325 µs), then `CallbackCurlData`:
   `nettle_sha1_update`, then `Tube::EnqueueBack` + `pthread_cond_signal` hand
   the 30-byte chunk to the fuse worker (handoff 7).
9. `curl_multi_info_read` reports `CURLMSG_DONE`. `VerifyAndFinalize` computes
   the SHA-1 and compares it with the expected hash. `ReleaseCurlHandle`.
10. A stop marker goes on the tube, and the 4-byte result code goes to the
    result pipe (handoff 8). The download thread goes back to `poll()`.

About 1 ms of the 2.47 ms wait is setup that only the first transfer after
mounting pays: a new curl handle, the DNS lookup and a new TCP connection.

### Fuse worker: commit and reply (3.39 – 3.66 ms)

![The last 370 µs of the cold open, enlarged](img/threading-cold-open-handback.svg)

*The hand-back, enlarged ten times. The chunk and the stop marker reach the fuse
worker 5 µs and 3 µs after they are queued. The cache manager reads the insert
command only after the reply has left.*

1. `Tube::PopFront` returns the chunk; `zlib::DecompressZStream2Sink` inflates 30
   bytes into 22 and `TransactionSink::Write` buffers them.
2. `Tube::PopFront` waits 81 µs for the stop marker, then `Pipe::Read` reads the
   result code; `DecompressFini`.
3. `PosixCacheManager::OpenFromTxn`: flushes the 22 bytes and reopens the
   transaction file read-only. This is the descriptor the open returns.
4. `PosixCacheManager::CommitTxn`: `close`, then
   `rename("./txn/fetch…", "./78/92cc48…")`, then `PosixQuotaManager::Insert`
   writes a 55-byte insert command to `pipe_lru_` (handoff 9).
5. `Fetcher::SignalWaitingThreads` removes the hash from `queues_download_`.
6. `fuse_reply_open` → `writev(/dev/fuse)` sends the reply (handoff 10).

The cache manager reads the insert command only after the reply has left, and it
only buffers it.

### Handoffs

Times in µs after the handler is entered. *Sent* is when the sending call
returned (for 1 and 3, when it was made). *Seen* is when the receiver ran again.

| # | From | To | Mechanism | Sent | Seen | Latency |
|--|--|--|--|--:|--:|--:|
| 1 | kernel | fuse worker | `FUSE_OPEN` request; `read(/dev/fuse)` returns | -66 | -8 | 59 µs |
| 2 | fuse worker | download thread | `write(pipe_jobs_)`, the 8-byte `JobInfo` pointer; `poll()` returns | 916 | 973 | 58 µs |
| 3 | download thread | curl resolver | `pthread_create` inside `curl_multi_socket_action` (returns at 1684) | 1480 | 1808 | 328 µs |
| 4 | curl resolver | download thread | `send()` on libcurl's socketpair; `poll()` wakes up | 1964 | 2014 | 50 µs |
| 5 | download thread | httpd | `send()`: HTTP GET `/cvmfs/test.cern.ch/data/78/92cc48…` | 2426 | | |
| 6 | httpd | download thread | response readable on the socket; `poll()` wakes up | | 2996 | 570 µs after 5 |
| 7 | download thread | fuse worker | `Tube::EnqueueBack` + `pthread_cond_signal`: the 30-byte chunk | 3384 | 3389 | 5 µs |
| 8 | download thread | fuse worker | stop marker on the tube, then `write(result pipe)`, 4 bytes | 3500 | 3503 | 3 µs |
| 9 | fuse worker | cache manager | `write(pipe_lru_)`, the 55-byte insert command; `read()` returns | 3628 | 3685 | 57 µs |
| 10 | fuse worker | kernel | `writev(/dev/fuse)`, the reply; `open()` returns in the application | 3655 | 3676 | 21 µs |

Two mechanisms carry the handoffs inside `cvmfs2`:

- **Pipes** ([`Pipe`](71-pipe.md)) wake a thread that sleeps in `poll()` or
  `read()`: `pipe_jobs_` (to the download thread), the per-job result pipe, and
  `pipe_lru_` (to the cache manager). They cost about 60 µs per wakeup in this
  trace.
- **Tubes** (`cvmfs/util/tube.h`, a mutex + condition variable queue) carry the
  data chunks and the stop marker from the download thread to the fuse worker.
  They cost 3–5 µs per wakeup.


## Warm open

The object is in the cache. The fuse worker never blocks, and no other thread
runs before the reply.

![Timeline of the warm open](img/threading-warm-open.svg)

*The warm open, at nine times the magnification of the cold-open figure. A is
the request from the kernel, B the touch command to the cache manager, C the
reply.*

- **No catalog query.** `lru::PathCache::Lookup` and `lru::InodeCache::Lookup`
  both hit, so there is no inode tracker walk and no SQLite statement.
- **No download.** `Fetcher::Fetch` ends in its first `OpenSelect`:
  `open64("./78/92cc48…", O_RDONLY)` returns a file descriptor.
- **A touch instead of an insert.** `PosixQuotaManager::Touch` writes a 48-byte
  command to `pipe_lru_`, which the cache manager reads (and buffers) after the
  reply.

The biggest item is `PosixCacheManager::GetPathInCache` (93 µs at `-O0`), which
only builds the string `./78/92cc48…`.


## Close

`loader::stub_release` → `cvmfs::cvmfs_release` takes 62 µs:
`PageCacheTracker::Close`, then `PosixCacheManager::Close` →
`FdRefcountMgr::Close` → `close(fd)`, then `fuse_reply_err`.


## Call trees

STL, allocator and SQLite internals are left out. `[n]` marks the handoffs from
the table above.

### Fuse worker, cold open (3.66 ms)

```
loader::stub_open                                         [1]  3.66 ms
├─ loader::FenceGuard → Fence::Enter                             1.6 µs
├─ cvmfs::cvmfs_open                                           3.66 ms
│  ├─ HighPrecisionTimer, fuse_req_ctx, FuseInterruptCue         1.0 µs
│  ├─ ClientCtxGuard → ClientCtx::Set                            2.0 µs
│  ├─ FuseRemounter::fence → Fence::Enter                        1.0 µs
│  ├─ AbstractCatalogManager::MangleInode                        0.1 µs
│  ├─ cvmfs::GetPathForInode                                    64.6 µs
│  │  ├─ lru::PathCache::Lookup                    (miss)        5.8 µs
│  │  ├─ glue::InodeTracker::FindPath → PathMap::LookupPath     37.6 µs
│  │  └─ lru::PathCache::Insert                                 17.1 µs
│  ├─ cvmfs::GetDirentForInode                                   309 µs
│  │  ├─ lru::InodeCache::Lookup                   (miss)        7.9 µs
│  │  ├─ glue::InodeTracker::FindPath                           17.3 µs
│  │  ├─ catalog::AbstractCatalogManager::LookupPath             245 µs
│  │  │  ├─ EnforceSqliteMemLimit, ReadLock                      1.1 µs
│  │  │  ├─ FindCatalog → Catalog::FindSubtree → FindChild ×2   27.0 µs
│  │  │  ├─ catalog::Catalog::LookupPath                         207 µs
│  │  │  │  ├─ NormalizePath → shash::Md5                        7.4 µs
│  │  │  │  └─ LookupMd5Path → LookupEntry                       199 µs
│  │  │  │     ├─ SqlLookupPathHash::BindPathHash                8.2 µs
│  │  │  │     ├─ sqlite::Sql::FetchRow → sqlite3_step           102 µs
│  │  │  │     ├─ SqlLookup::GetDirent (sqlite3_column_* ×14)   35.7 µs
│  │  │  │     ├─ Catalog::FixTransitionPoint                    0.4 µs
│  │  │  │     └─ sqlite::Sql::Reset → sqlite3_reset            46.9 µs
│  │  │  └─ Unlock                                               0.7 µs
│  │  └─ lru::InodeCache::Insert                                20.7 µs
│  ├─ CheckVoms, Tracer::Trace, perf::Inc(n_fs_open)             1.5 µs
│  ├─ IsBundleTrigger, IsChunkedFile, IsDirectIo   (all false)   0.3 µs
│  ├─ DirectoryEntryBase::GetStatStructure                       4.0 µs
│  ├─ glue::PageCacheTracker::Open                 (inode 261)   8.9 µs
│  ├─ Fence::Leave                                               0.1 µs
│  ├─ CacheManager::Label, LabeledObject                        20.0 µs
│  ├─ cvmfs::Fetcher::Fetch                                     3.20 ms
│  │  ├─ OpenSelect → PosixCacheManager::Open                    124 µs
│  │  │  └─ FdRefcountMgr::Open → open64("./78/92cc48…")  = -1  33.1 µs
│  │  ├─ GetTls             (first fetch: JobInfo, MakePipe)    65.0 µs
│  │  ├─ pthread_mutex_lock(lock_queues_download_)               0.5 µs
│  │  ├─ OpenSelect again → open64(…)        (still -1)         45.2 µs
│  │  ├─ queues_download_[hash] = …, pthread_mutex_unlock
│  │  ├─ PosixCacheManager::StartTxn                             117 µs
│  │  │  └─ mkstemp64("./txn/fetchXXXXXX")                      66.5 µs
│  │  ├─ CtrlTxn, TransactionSink, JobInfo::Set*                 4.0 µs
│  │  ├─ download::DownloadManager::Fetch                       2.64 ms
│  │  │  ├─ PrepareDownloadDestination                           0.5 µs
│  │  │  ├─ JobInfo::CreatePipeJobResults → pipe                13.7 µs
│  │  │  ├─ JobInfo::CreateDataTube → Tube::Init                 9.1 µs
│  │  │  ├─ Pipe::Write(pipe_jobs_) → write          [2]         8.6 µs
│  │  │  ├─ Tube::PopFront        (blocked 2.47 ms)  [7]        2.48 ms
│  │  │  ├─ zlib::DecompressZStream2Sink   (30 → 22 bytes)       6.3 µs
│  │  │  │  ├─ inflate                                           4.4 µs
│  │  │  │  └─ TransactionSink::Write → PosixCacheManager::Write 1.3 µs
│  │  │  ├─ Tube::PopFront        (blocked 81 µs)    [8]        88.1 µs
│  │  │  ├─ Pipe::Read(result pipe) → read  (4 bytes)            3.2 µs
│  │  │  └─ zlib::DecompressFini → inflateEnd                    1.6 µs
│  │  ├─ PosixCacheManager::OpenFromTxn                         40.1 µs
│  │  │  ├─ Flush → write(txn fd)              (22 bytes)       21.6 µs
│  │  │  └─ FdRefcountMgr::Open → open64("./txn/fetch…")        11.6 µs
│  │  ├─ PosixCacheManager::CommitTxn                           75.8 µs
│  │  │  ├─ close(txn fd)                                        8.1 µs
│  │  │  ├─ Rename → rename("./txn/fetch…", "./78/92cc48…")     18.5 µs
│  │  │  └─ PosixQuotaManager::Insert → … → write    [9]        42.9 µs
│  │  └─ Fetcher::SignalWaitingThreads                          13.0 µs
│  ├─ IncAndCheckNoOpenFiles, FillOpenFlags                      1.0 µs
│  └─ fuse_reply_open → writev(/dev/fuse)            [10]        8.6 µs
└─ ~FenceGuard → loader::Fence::Leave                            0.2 µs
```

### Download thread, cold open

```
DownloadManager::MainDownload                 (loop entered at mount time)
├─ poll                       (pipe_jobs_ readable)     [2]
├─ Pipe::Read(pipe_jobs_) → read      (JobInfo pointer)          6.0 µs
├─ AcquireCurlHandle                                            96.4 µs
│  └─ curl_easy_init                                            18.6 µs
├─ InitializeRequest                                            29.0 µs
│  ├─ HeaderLists::DuplicateList                                10.5 µs
│  ├─ zlib::DecompressInit → inflateInit_                        5.8 µs
│  └─ shash::Init → nettle_sha1_init                             2.0 µs
├─ SetUrlOptions                                                 199 µs
│  ├─ ChooseProxyUnlocked                                       27.5 µs
│  └─ EscapeUrl                                                 86.1 µs
├─ curl_multi_add_handle                                         6.6 µs
├─ curl_multi_socket_action           (start transfer)           376 µs
│  ├─ curl_url_set, curl_url_get ×9                             77.2 µs
│  ├─ getenv("no_proxy"), getenv("NO_PROXY")                     2.9 µs
│  ├─ socketpair                                                24.2 µs
│  ├─ pthread_create          (resolver thread)     [3]          204 µs
│  └─ CallbackCurlSocket      (socketpair → watch_fds_)          1.4 µs
├─ poll                       (blocked 313 µs)      [4]          341 µs
├─ curl_multi_socket_action                                      398 µs
│  ├─ pthread_join, close ×2                                    23.6 µs
│  ├─ socket(AF_INET6, SOCK_STREAM), setsockopt, fcntl ×2       24.2 µs
│  ├─ connect                 (non-blocking)                     118 µs
│  ├─ poll, getsockopt, getpeername, getsockname                 7.5 µs
│  ├─ send                    (HTTP GET)            [5]         60.9 µs
│  └─ recv                    (nothing yet)                      2.7 µs
├─ poll                       (blocked 546 µs)      [6]          561 µs
├─ curl_multi_socket_action                                      391 µs
│  ├─ recv                                                       4.3 µs
│  ├─ download::CallbackCurlHeader ×11                           325 µs
│  └─ download::CallbackCurlData                                22.0 µs
│     ├─ shash::Update → nettle_sha1_update                      2.9 µs
│     └─ Tube::EnqueueBack → pthread_cond_signal    [7]         11.8 µs
├─ curl_multi_info_read, curl_easy_getinfo ×2, curl_multi_remove_handle  7.0 µs
├─ VerifyAndFinalize(CURLE_OK)                                  17.7 µs
│  ├─ UpdateStatistics                                           1.1 µs
│  ├─ shash::Final → nettle_sha1_digest                          3.3 µs
│  └─ CanRetry                                                   2.1 µs
├─ ReleaseCurlHandle                                            71.1 µs
├─ Tube::EnqueueBack(stop marker) → pthread_cond_signal  [8]     3.9 µs
├─ Pipe::Write(result pipe) → write   (4 bytes)                  4.6 µs
└─ poll                       (blocks again, timeout -1)
```

### Curl resolver, cold open

```
libcurl resolver thread                             [3]
├─ curl_msnprintf             (port number to string)            5.8 µs
├─ getaddrinfo("localhost", "80")                                139 µs
├─ freeaddrinfo                                                  0.2 µs
└─ send                       (wakes the download thread) [4]    8.4 µs
```

The thread is joined 100 µs after it finishes.

### Cache manager, after the cold open

```
PosixQuotaManager::MainCommandServer          (loop entered at mount time)
├─ read(pipe_lru_)            (48-byte LruCommand)  [9]
├─ LruCommand::GetSize                                           0.2 µs
├─ ReadPipe → read            (7-byte description)               6.3 µs
└─ read(pipe_lru_)            (blocks again; insert stays buffered)
```

### Fuse worker, warm open (0.27 ms)

```
loader::stub_open                                                 272 µs
├─ loader::FenceGuard → Fence::Enter                             1.6 µs
└─ cvmfs::cvmfs_open                                              269 µs
   ├─ fuse_req_ctx, FuseInterruptCue, ClientCtxGuard             2.9 µs
   ├─ FuseRemounter::fence → Fence::Enter                        1.0 µs
   ├─ cvmfs::GetPathForInode                                    25.9 µs
   │  └─ lru::PathCache::Lookup                    (hit)        25.1 µs
   ├─ cvmfs::GetDirentForInode                                  18.6 µs
   │  └─ lru::InodeCache::Lookup         (hit: no SQLite query) 17.7 µs
   ├─ CheckVoms, GetStatStructure                                4.4 µs
   ├─ glue::PageCacheTracker::Open                              16.1 µs
   ├─ CacheManager::Label, LabeledObject                         7.6 µs
   ├─ cvmfs::Fetcher::Fetch                                      139 µs
   │  └─ OpenSelect → PosixCacheManager::Open                    136 µs
   │     ├─ GetPathInCache         (builds "./78/92cc48…")      92.7 µs
   │     ├─ FdRefcountMgr::Open                                 26.9 µs
   │     │  └─ open64("./78/92cc48…", O_RDONLY)   → fd          13.0 µs
   │     └─ PosixQuotaManager::Touch → WritePipe → write (48 B) 13.0 µs
   ├─ IncAndCheckNoOpenFiles, FillOpenFlags                      1.6 µs
   └─ fuse_reply_open → writev(/dev/fuse)                       10.8 µs
```

### Fuse worker, close (0.06 ms)

```
loader::stub_release                                            62.0 µs
├─ loader::FenceGuard → Fence::Enter                             1.6 µs
└─ cvmfs::cvmfs_release                                         59.1 µs
   ├─ glue::PageCacheTracker::Close                             17.3 µs
   ├─ PosixCacheManager::Close                                  21.1 µs
   │  └─ FdRefcountMgr::Close                                   18.9 µs
   │     └─ close(fd)                                            7.6 µs
   ├─ FileSystem::no_open_files                                  0.1 µs
   └─ fuse_reply_err → writev(/dev/fuse)                        15.0 µs
```


## Limitations of this trace

- **Durations are inflated.** Everything was built with `-O0` and traced.
  Compare the times with each other only.
- **First download on the mount.** It includes creating the curl handle, the DNS
  lookup and a new TCP connection.
- **One file type.** `/good/1` is a small, compressed, non-chunked file. Chunked
  and external files take other branches.
- **No path walk.** The `stat` runs first, so the window holds only the open
  request.
- **Cache manager in-process.** `CVMFS_SHARED_CACHE=no` makes it a thread of the
  same recording. The default is a separate process.
- **System libraries.** libfuse3 and libcurl are not instrumented. Only calls
  into them and their own library calls are visible.


## How it was recorded

- `cvmfs2`, the fuse3 stub and module, the util and crypto libraries and the
  vendored sqlite, zlib and c-ares were compiled with `-O0 -g -pg`
  (`-DENABLE_UFTRACE=ON`, see [Profiling with uftrace](61-profiling-with-uftrace.md)).
- `uftrace record --nest-libcall` (uftrace v0.20), with the stub and the fuse
  module preloaded through `LD_PRELOAD`. `cvmfs2` loads them with `dlopen`, and
  uftrace neither hooks library calls in such modules nor maps their
  dependencies.
- Private mount of `test.cern.ch` through `sudo`, server `http://localhost`,
  proxy `DIRECT`.
- Sequence: `stat`, `open`, `close`, `open`, `close`, unmount.
- Durations come from the plain recording. Paths and byte counts come from a
  second recording made with `uftrace record -a` (arguments and return values).
- The trace was taken on `devel` at commit `18da3beef`.
