# Core Subsystems: Orchestration, Planning & Transactional WAL

## 1. The Orchestrator (`core/orchestrator.py`)
The Orchestrator drives the closed-loop intelligence cycle: **Reconnaissance ➔ Planning ➔ Execution ➔ Analysis ➔ Feedback**. It schedules execution steps into parallel waves bounded by strict concurrency limits.

## 2. The Planner (`core/planner.py`)
Transforms raw intelligence feeds into a structured, dependency-aware execution plan. It automatically prioritizes discovery before deeper reconnaissance and data collection.

## 3. Secure Transactional WAL (`core/wal.py`)
To prevent data loss during sudden crashes or terminations, HELIOS-NET employs a Write-Ahead Log featuring:
- **At-Rest Authentication:** Records are encrypted using HMAC-SHA256 and stream cipher derivation.
- **Atomic Transactions:** Enforces `BEGIN`, `COMMIT`, and `ROLLBACK` semantics.
- **Crash Recovery:** Automatically replays committed LSNs (Log Sequence Numbers) upon startup.
