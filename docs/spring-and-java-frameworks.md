# Spring & Java Frameworks

## Aspect-Oriented Programming (AOP)
Aspect-oriented programming is a programming paradigm that allows modularizing crosscutting concerns. The idea of AOP is to remove crosscutting concerns from an application's main logic and implement them in dedicated units called **aspects**.

**Typical crosscutting concerns:** transaction management, logging, security, retry.

!!! info
    The Spring Framework provides first-class support for AOP with its interceptor-based approach.


## Spring Batch

Spring Batch is a framework for building batch applications in Java/Spring.

### Core Components

| Term | Definition |
|------|------------|
| **Job** | An application component representing a batch process — a sequence of steps |
| **Job Parameters** | Define the instance of a job |
| **Job Instance** | A specific run of a job. `JobInstance = Job + JobParameters` |
| **Job Repository** | An infrastructure component that persists job execution metadata |
| **Job Launcher** | An infrastructure component that starts job executions. Entry point to launch a job |
| **Step** | A phase in a job; a job is a sequence of steps |
| **Tasklet** | A transactional, potentially repeatable process occurring in a step |
| **Item** | A record read from or written to a data source |
| **Chunk** | A list of items of a given size |
| **Item Reader** | A component responsible for reading items from a data source |
| **Item Processor** | A component responsible for processing (transforming, validating, or filtering) items before writing |
| **Item Writer** | A component responsible for writing a chunk to a data source |
| **Job Listener** | Intercepts job execution; supports before/after job events. Useful for notifying external systems of failures |

!!! note
    **Spring Batch Admin** — An open source project from SpringSource that provides a web-based UI for Spring Batch applications.
