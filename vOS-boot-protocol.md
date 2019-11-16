// to-do!

```c
struct boot_info_t {
    uintptr_t kernel_base;
    uint32_t kernel_len;
    uintptr_t kernel_entry;
    uintptr_t ramdisk_base;
    uint32_t ramdisk_len;
    char* cmdline;
    uint32_t cmdline_len;
    struct memmap_t* memory_map;
}
```

Memory map
```
+------------+-------------------------------------+
| 0x00100000 | kernel, mapped to 0xfffffff80000000 |
+------------+-------------------------------------+
```