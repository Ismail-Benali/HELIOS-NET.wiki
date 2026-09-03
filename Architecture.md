# Polyglot Architecture & Inter-Process Communication (IPC)

## 1. The Polyglot Paradigm
HELIOS-NET rejects single-language bottlenecks by delegating tasks to their optimal systems-level counterparts:
- **Python (The Orchestrator):** Manages high-level state machines, closed-loop planning, graph pathfinding, and cli orchestration.
- **Go (The Network Engine):** Executes ultra-fast asynchronous port scanning via lightweight Goroutines (`goscan.exe`), raw packet handshakes (`rawsync.exe`), and polymorphic DNS tunneling (`covert.exe`).
- **C (User-Mode Primitives):** Delivers memory-speed pattern matching (`c_matcher.exe`), direct system calls (`direct_syscalls.exe`), and protocol verification (`verifier.exe`).

## 2. Fault Isolation & IPC via Subprocess
Inter-process communication between the Python orchestrator and native binaries is strictly decoupled through non-blocking `subprocess` execution pipes and structured JSON streams. 
- If a native binary encounters an unexpected instrumentation block or fault, Python isolates the exception, triggers the autonomous mutation engine, and routes around the failure without crashing the master orchestrator.
