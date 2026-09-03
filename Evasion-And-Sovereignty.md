# Sovereign Core, Evasion & Direct Syscalls

## 1. Direct Syscalls & API Hooking Evasion (`transport/evasion/direct_syscalls.exe`)
To bypass user-mode API hooking implemented by EDR solutions, HELIOS-NET parses the PE export table of `NTDLL` directly in memory to resolve clean, unhooked System Service Numbers (SSN) dynamically.

## 2. Runtime XOR Memory Obfuscation (`transport/evasion/evasion.c`)
Sensitive payloads and strings remain encrypted in static storage and are decrypted in RAM strictly at execution time, defeating static YARA and signature scanners.

## 3. Ring 0 Kernel Filter Driver Skeleton (`transport/rootkit/kernel_filter.c`)
Provides a foundational WDM/WFP kernel-mode driver framework designed for invisible network stack interception at Ring 0.
