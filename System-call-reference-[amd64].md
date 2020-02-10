| Name      | rax    | rdi      | rsi | r8 | r9 |
| --------- | ------ | -------- | --- | -- | -- |
| ProcessExit  | 0x1001 | `error_code int` | | | |
| ProcessGetCurrentId  | 0x1002 | `result_pid &int` | | | |
| ProcessGetCurrentThreadId  | 0x1003 | `result_tid &int` | | | |
| MemoryHeapAlloc  | 0x1041 | `result_ptr voidptr` | `size u64` | | |
| MemoryHeapFree  | 0x1042 | `ptr voidptr` | | | |
| MemoryVirtualAlloc  | 0x1043 | `result_ptr voidptr` | `pages u64` | `flags u32` | |
| MemoryVirtualFree  | 0x1044 | `ptr voidptr` | | | |
| MemoryPhysicalMap  | 0x1051 | `result_ptr voidptr` | `phys_addr voidptr` | `size u64` | |
| MemoryPhysicalUnmap  | 0x1052 | `ptr voidptr` | | | |
| DebugLog  | 0x1337 | `message byteptr` | | | |