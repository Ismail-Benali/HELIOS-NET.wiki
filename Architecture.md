# Polyglot Architecture & Inter-Process Communication (IPC)

## 1. The Polyglot Paradigm
HELIOS-NET rejects single-language bottlenecks by delegating tasks to their optimal systems-level counterparts:
- **Python (The Mastermind):** Manages high-level state machines, closed-loop intelligence loops, graph pathfinding, and cli orchestration.
- **Go (The Network Muscle):** Executes ultra-fast asynchronous port scanning via lightweight Goroutines (`goscan.exe`), raw packet handshakes (`rawsync.exe`), and polymorphic DNS tunneling (`covert.exe`).
- **C (The Sovereign Core):** Delivers SIMD-speed memory pattern matching (`c_matcher.exe`), direct system calls (`direct_syscalls.exe`), and protocol fuzzing (`protocol_fuzzer.exe`).

## 2. Fault Isolation & IPC via Subprocess
Inter-process communication between the Python orchestrator and native binaries is strictly decoupled through non-blocking `subprocess` execution pipes and structured JSON streams. 
- If a native binary encounters an unexpected EDR block or fault, Python isolates the exception, triggers the autonomous mutation engine, and routes around the failure without crashing the master orchestrator.
