*SmartFormat* makes heavy use of caching and object pooling for expensive operations, which both require `static` containers.

`SmartFormatter`s and `Parser`s require one instance per thread.

## Multi-Threading, `async` context
    
When instantiating `SmartFormatter`s from different threads, `SmartSettings.IsThreadSafeMode=true` **must** be set, so that thread-safe containers are used. This brings an inherent performance penalty.

**Note:** The simplified `Smart.Format(...)` API overloads use a static `SmartFormatter` instance which is **not** thread-safe. Call `Smart.CreateDefaultSmartFormat()` to create a `SmartFormatter` with defaults.

## Single-Threading 

When instantiating `SmartFormatter`s from a single thread, `SmartSettings.IsThreadSafeMode=false` **should** be set for avoiding the multithreading overhead and thus for best performance. This is the default.

The static `Smart.Format(...)` API overloads are allowed here.
