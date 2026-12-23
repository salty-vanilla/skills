# Python

- Check target version and type checker settings. Trace implicit contracts across functions for dictionary keys, absence versus None and string state names.
- Distinguish static hints, runtime validation and internal representation. Verify guarantees from existing TypedDict, dataclass or Pydantic use. Avoid replacing every small one-off dictionary.
- Describe extra work to understand or isolate one step caused by import-time settings or client initialization, shared mutable values, decorators and dynamic registration.
- Trace exception-to-value conversions, sync/async boundaries and resource ownership. Skip wrappers where fixtures or substitution points suffice.
