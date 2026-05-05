# System Design & Architecture


## Scaling
Scaling is the capability of a system to increase total throughput under an increased load when you add resources (typically hardware).

- **Vertical Scaling (Scale Up)** — Getting a bigger, better, and faster machine that hosts the application to reach the desired performance.
- **Horizontal Scaling (Scale Out)** — Adding more processing nodes (or machines) to a system to handle load. This approach aims to distribute processing remotely on several nodes.


## Software Architecture
The software architecture of a computing system is the set of structures needed to reason about the system, which comprise software elements, relations among them, and properties of both.


## Loosely Coupled System
A loosely coupled system is one in which each of its components has, or makes use of, little or no knowledge of the definitions of other separate components.


## God Classes
God classes are the bloated classes that are used throughout an application. A god class typically implements business logic for many different aspects of the application.


## Pattern
A pattern is a generalized outline of a reusable solution to a recurring problem. Each pattern describes a problem which occurs over and over again in our environment, and then describes the core of the solution to that problem, in such a way that you can use this solution a million times over, without ever doing it the same way twice.


## Microservices
Microservices is a software architecture pattern where an application is a collection of loosely coupled services. The scope and functionality of services is small and fine-grained, focusing on data, business, or function domains.

**Advantages:**

1. Parallel development of services
2. Independent continuous deployment
3. Separate horizontal scaling
4. Ease of service refactoring
5. Separate codebase for separate services
6. Polyglot usage


## System Design Characteristics

### Scalability
Ability to add more machines or resources to manage increased load. The system should remain efficient even with a significant increase in users and resources.

### Heterogeneity
A system's ability to deal with a variety of hardware, networks, operating systems, and software components working together.

### Resiliency
Ability of a system to quickly restore to its original state or bounce back after a failure.

### Fault Tolerance
Ability of a system to continue operating properly in the event of the failure of some of its components. Fault-tolerant systems are designed to eliminate single points of failure where downtime is unacceptable.

### Openness
Ability of a system to be flexible and adaptable, allowing new resources and services to be added as needed.

### Reliability
Ability of a system or component to perform its required functions under stated conditions for a specified period of time without failure. It is about ensuring a system is dependable and can consistently perform its intended function correctly and accurately.

### Redundancy
Duplication of critical components or functions of a system with the intention of increasing reliability. It involves creating extra instances of each system component or process, so if one fails, the duplicated components can take over.

### Failover
The process of automatically switching to a redundant or standby system upon the failure or abnormal termination of the currently active system.

### Robustness
Ability of a system to handle not just the expected, but also the unexpected — including unexpected inputs, high loads, attacks, and security breaches. A robust system is designed to prevent failures from occurring in the first place.

### Availability
The accessibility or readiness for use of a system, service, or resource.

### High Availability
Systems designed to be operational for a very high percentage of the time, typically aiming for **99.999%** uptime (the "five nines"), which equates to approximately **5.26 minutes of downtime per year**.

### Measurability
The ability of a system to be measured or quantified, allowing data to be recorded and analysed about its behaviour and performance.
