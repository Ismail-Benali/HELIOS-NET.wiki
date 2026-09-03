# User-Mode Evasion, Direct Syscalls & In-Memory Execution

## 1. Direct Syscalls & API Hooking Evasion (`transport/evasion/direct_syscalls.exe`)
To bypass user-mode API hooking implemented by EDR solutions, HELIOS-NET parses the PE export table of `NTDLL` directly in memory to resolve clean, unhooked System Service Numbers (SSN) dynamically.

## 2. Runtime In-Memory Obfuscation (`transport/evasion/evasion.c`)
Sensitive blobs and strings remain encrypted in static storage and are decrypted in RAM strictly at execution time, defeating static YARA and signature scanners.

## 3. In-Memory Execution (`transport/c_loader/memory_loader.exe`)
Encrypted blobs are reflectively loaded and executed entirely in memory without touching disk.

> **Design note:** Evasion is intentionally confined to **user mode (Ring 3)**. No kernel-mode (Ring 0) drivers are included or planned. User-mode primitives (indirect syscalls, API unhooking, memory encryption) are sufficient for authorized red-teaming engagements and avoid the driver-certification and patch-guard complexity of kernel-level code.
