*SmartFormat* makes heavy use of caching and object pooling for expensive operations, which both require `static` containers.

The same `SmartFormatter` and `Parser` instances can never be used across different threads.

## Instantiating `SmartFormatter`s from different threads: 
    
`SmartSettings.IsThreadSafeMode=true` **must** be set, so that thread-safe containers are used. This brings an inherent performance penalty.

**Note:** The simplified `Smart.Format(...)` API overloads use a static `SmartFormatter` instance which is **not** thread-safe. Call `Smart.CreateDefaultSmartFormat()` to create a `SmartFormatter` with defaults.

## Instantiating `SmartFormatter`s from a single thread: 

With `SmartSettings.IsThreadSafeMode=false` **should** be set for avoiding the multithreading overhead and thus for best performance. This is the default.

The static `Smart.Format(...)` API overloads are allowed here.
