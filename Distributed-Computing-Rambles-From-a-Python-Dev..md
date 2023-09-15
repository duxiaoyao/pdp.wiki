## 硬件算力
Single Core => Multi-cores => Multi-CPUs => Multi-GPUS => Multi-nodes  
Single host => Multi-hosts  

## 软件支持
Coroutines, multi-threads, multi-processes  

## 关键要点
### IPC
Inter-process Communication: queue, pipe, socket  

### Process Synchronization
lock/rlock reentrant-lock, semaphore, barrier, etc.  

### Shared state  
**Three angles of views**  
- storage: serialization/deserialization, memory (OS-supported, direct access), file  
- interface: bytes buffer, python objects  
- process: in-process, out-process
- host: in-host, cross-host

**Example**
- Coroutines: good for IO-intensive scenarios, single core
- Multi-threads: good for IO-intensive scenarios, multi-cores, GIL issue
- Multi-processes with serialization/deserialization: best for CPU-intensive scenarios and small data exchange, simple
- multiprocessing.shared_memory SharedMemory & SharedMemoryManager(manage shared memory blocks): OS-supported direct-access shared memory, bytes buffer, in-process, in-host; recommended for single host scenarios  
- multiprocessing Value/Array: os-supported direct-access shared memory, ctypes objects, in-process, in-host
- multiprocessing.managers BaseManager/SyncManager: shared memory, proxy objects, out-process, in-host & cross-host
- file: bytes buffer or python objects, in-process, in-host or cross-host (NFS)
- memmap file: bytes buffer, in-process, in-host or cross-host (NFS); numpy.memmap  
- redis: shared memory (optional file-backed persistence), redis data structures, out-process, in-host or cross-host
- db: file (optimized with shared memory cache), sql data types, in-process (SQLite, DuckDB) or out-process (PostgreSQL), in-host or cross-host
- Ray: configurable storage options (serialization/deserialization, shared memory, redis etc.), objects, in-process or out-process, in-host or cross-host; recommended for large scale computing scenarios, prefer over dask & joblib
