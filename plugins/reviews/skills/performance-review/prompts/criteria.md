For each path in scope, trace a realistic operation from its caller to the final consumer. Follow the data across calls, tasks, and I/O. Count how often each step runs per operation, including work repeated for each item, update, or retry.

### Work to Eliminate

- **Unused work.** Identify who consumes each result. Flag eager computation or fetching for branches that never use it, work that continues after the answer is known, and special cases the general path already handles.
- **Repeated work.** Look for separate steps that scan the same input, derive the same value, or repeatedly parse or serialize the same data. Check which inputs change between executions. Move invariant work to the narrowest scope that can share it safely.
- **Defensive programming.** Flag repeated validation, redundant presence checks, and fallback or error handling for impossible states. Show where validation or construction established the guarantee and why it still holds (e.g., a parser required a field and the resulting record is immutable). Keep validation at trust boundaries and handle failures that remain possible with valid inputs.
- **Avoidable allocations.** Follow temporary data structures and buffers to their last use. Look for intermediate collections consumed once, copies made only to read data, and growing accumulators copied on every iteration. Check whether the consumer can use the original value or process each item directly. Preserve required snapshots and ownership boundaries.

### Control Flow and Lifetimes

- **Implicit state machines.** Trace flags, sentinels, and repeated guards back to the transitions they represent. Where several layers rediscover the same state, show how one explicit transition or an early return eliminates checks or duplicate work.
- **Asynchronous overhead.** Look for redundant wrappers around asynchronous operations (e.g., `Promise` in JavaScript or `Future` in Rust). Count the tasks, suspensions, and scheduling steps each item actually incurs. Check whether synchronous work needs separate scheduling. Preserve error propagation, cancellation, and observable ordering.
- **Resource lifetimes.** Compare the last use of each handle, subscription, lock, or large buffer with its release. Check early exits and failures. Where resources stay live across unrelated work, look for a narrower scope with automatic cleanup (e.g., `with` in Python or `using` in C#).

### Cost That Grows with Load

- **Traversal.** Count element visits even when the overall complexity stays linear. Verify how many passes a sequence of collection operations actually makes. Lazy operations (e.g., Java streams or Rust iterators) may already share a pass. Check whether separate scans can be combined. For nested scans and repeated lookups, check for an existing index before proposing a new map or set.
- **I/O and blocking.** Count round trips per operation. Look for duplicate requests, one query per item, independent calls run in sequence, locks held across I/O, and work that stalls an event loop, UI thread, or worker pool. Respect ordering and concurrency limits.
- **Memory.** Check how much data stays live and for how long. Flag unbounded caches and buffers, whole datasets loaded for incremental consumers, and reads that can stop early, stream, or paginate.

### Evidence

For each finding, name the triggering caller and compare the work done today with the simplest behavior-preserving alternative. Quantify the difference at realistic input sizes and call frequencies in passes, checks, allocations, bytes, round trips, or time. Look for the same cause across the assignment.

Prefer removing work before caching, indexing, or parallelizing it. Account for any new setup, storage, or invalidation cost. Skip incidental micro-optimizations off the hot path.

When impact depends on runtime behavior, specify a representative end-to-end benchmark. Run benchmarks one at a time when permitted. Compare the baseline and candidate under the same workload across repeated runs. Report elapsed time, CPU usage, peak memory, and run-to-run variation where available. Separate cold and warm runs when caching matters. Reserve speedup and bottleneck claims for measured results.
