| Name      | rax    | rdi      | rsi | r8 | r9 |
| --------- | ------ | -------- | --- | -- | -- |
| ProcessExit  | 0x1001 | `error_code int` | | | |
| ProcessGetCurrentId  | 0x1002 | `result_pid &int` | | | |
| ProcessGetCurrentThreadId  | 0x1003 | `result_tid &int` | | | |
| DebugLog  | 0x1337 | `message byteptr` | | | |