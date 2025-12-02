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

###

