# abyss-core

Core network module of abyss browser. Operates a QUIC host and provide interfaces for low-level communication. Provides abyss world neighbor discovery.

## DLL Interface

### Return Value Conventions
```
EOF               = -1
ERROR             = -1
INVALID_ARGUMENTS = -2
BUFFER_OVERFLOW   = -3
REMOTE_ERROR      = -4  //peer error.
INVALID_HANDLE    = -99 //for method calls
```

### Internal Helpers
This functions are not exposed, but are used on the DLL boundary for consistent interface design.

```
marshalError(err) C.uintptr_t // marshals error object
```

### Debug Watchdog
The watchdog keeps track of the number of exposed handles and DLL export function calls to detect memory leak and deadlock.
Exported functions and handles must report to the watchdog.
This will be excluded in the release build profile in the future. Currently, watchdog also provides logging (bad design, temporary for convenience)

### 



