# Go

- Infer responsibilities from packages and exported symbols. Must unrelated callers track internal representation changes? A name like util alone warrants no split.
- Compare methods callers use with test doubles. If doubles must track unused methods, consider a small consumer-defined interface. Keep concrete types when sufficient.
- Trace zero values, nil, pointers and ownership of shared slice and map mutations. If callers repeatedly classify or translate errors, find a boundary that retains necessary information.
- Identify required inputs hidden in context, goroutine lifetimes, cancellation and responsibility for closing channels. Describe extra tracing and test setup.
- Can decisions involving init, globals, time or database connections be checked independently? Prefer a small function or argument when it solves the problem without DI infrastructure or another layer.
