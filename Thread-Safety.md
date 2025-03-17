## Preface

*SmartFormat* makes heavy use of caching and object pooling for expensive operations, which both use `static` containers for best efficiency. That means, that these containers are shared between all instances of `SmartFormatter`.

Depending on whether `SmartSettings.IsThreadSafeMode` is set to `true` or `false`, different containers are used. Containers that are not thread-safe are faster, but can only be used in a single-threaded context.

## Multi-Threading
    
When using a `SmartFormatter` instance from different threads, `SmartSettings.IsThreadSafeMode=true` **must** be set (which is the default since *v3.1.0*), so that thread-safe containers are used. This brings some inherent performance penalty.

Versions **from v3.6.0** onwards have been optimized for multi-threading:

The `SmartFormatter`s `Format...` methods are thread-safe. The same is true for `Smart.Default` static `SmartFormatter` instance. Thread-safety is assured as long as no `SmartSettings` or instance properties are changed while using the `SmartFormatter` instance for formatting.

The `Parser` method `ParseFormat` is thread-safe, as long as no `ParserSettings` or instance properties are changed while using the `Parser` instance for parsing.

If custom `ISource` or `IFormatter` implementations are used, they must be thread-safe, or can only be used in a single-threaded context.

**Note:** 

Versions **before v3.6.0** were using the `ThreadStatic` attribute for the `SmartFormatter` instance returned by `Smart.Default`. This means, that a new, isolated `SmartFormatter` instance was created for each thread. Any changes to this instance only had effect within the thread (not for all threads).

## Single-Threading 

When instantiating `SmartFormatter`s from a single thread, `SmartSettings.IsThreadSafeMode=false` **should** be set for avoiding the multi-threading overhead and thus for best performance. The default, however, is `SmartSettings.IsThreadSafeMode=true`
