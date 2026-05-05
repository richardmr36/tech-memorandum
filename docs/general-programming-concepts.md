# General Programming Concepts


## Batch Applications
Batch applications process large amounts of data without human intervention.

| Property | Description |
|----------|-------------|
| **Large data volume** | Must be able to handle large volumes of data to import, export, or compute |
| **Automation** | Must run without user interaction except for serious problem resolution |
| **Robustness** | Must handle invalid data without crashing or aborting prematurely |
| **Reliability** | Must keep track of what goes wrong and when (logging, notification) |
| **Performance** | Must finish processing within a dedicated time window or avoid disturbing other running applications |


## Transaction
A transaction is a grouping of tasks that must be processed **atomically**. If any of the tasks fail, the changes made by any of the successful tasks are rolled back. A failure results in the system returning to its original unmodified state.


## Idempotent Operation
An idempotent operation is one that has **no additional effect** if it is called more than once with the same input parameters.

!!! example
    Removing an item from a set is idempotent — removing it again has no additional effect.


## Transient Exception
An exception is transient when an operation fails at first, but a new attempt — even immediately after the failure — is successful.

!!! example
    Concurrency exceptions are a typical example.


## Cron
The cron program is the de facto job scheduler on UNIX-like systems. The name comes from the Greek *chronos* (time). Cron enables launching commands or shell scripts periodically using **cron expressions**.

!!! note
    The system-wide crontab file is stored in `/etc/`.
