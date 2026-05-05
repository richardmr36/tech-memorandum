# Cloud & DevOps


## Cloud Computing
Cloud computing is a model for enabling ubiquitous, convenient, on-demand network access to a shared pool of configurable computing resources (e.g., networks, servers, storage, applications, and services) that can be rapidly provisioned and released with minimal management effort or service provider interaction.

### Principles
1. **Automated** — Hands off
2. **Instrumented** — What's going on
3. **Resilient** — Failure is planned for
4. **Adaptive** — Change is inevitable
5. **Secure** — A must

### Characteristics
1. Uses dynamic, shared and virtual infrastructure (resource pooling)
2. Offers services in an on-demand, self-service model
3. Scales rapidly and elastically
4. Meters consumption
5. Available across common networks (ubiquitous network access)


## Delivery Models

| Model | Description |
|-------|-------------|
| **SaaS** (Software as a Service) | Finished applications that you rent and customize |
| **PaaS** (Platform as a Service) | Develop, run and manage apps without building/maintaining infrastructure |
| **IaaS** (Infrastructure as a Service) | 3rd party provider hosts hardware, software, servers, storage, and other infrastructure |

## Deployment Models

| Model | Key Trait |
|-------|-----------|
| **Private Cloud** | More secure |
| **Public Cloud** | Elastic scaling (scale based on load) |
| **Hybrid Cloud** | Seamless combination |


## Twelve-Factor App
A methodology for building scalable, maintainable cloud-native applications.

| # | Factor | Summary |
|---|--------|---------|
| 1 | **Codebase** | 1 codebase, many deployments, tracked by version control |
| 2 | **Dependencies** | Explicitly declare and isolate dependencies |
| 3 | **Config** | Store config in the environment; never group into named deployments |
| 4 | **Backing Services** | Treat as attached resources; no diff between local and 3rd party |
| 5 | **Build, Release, Run** | Build → Release (binary + config) → Run; releases are immutable |
| 6 | **Processes** | Execute as one or more stateless, share-nothing processes |
| 7 | **Port Binding** | Export services via port binding only |
| 8 | **Concurrency** | Scale out via the process model; distribute load horizontally |
| 9 | **Disposability** | Fast startup, graceful shutdown; support short requests and queuing |
| 10 | **Dev/Prod Parity** | Keep dev/test/stage/prod as similar as possible |
| 11 | **Logs** | Treat logs as event streams; app should not manage or route logs |
| 12 | **Admin Processes** | Run admin tasks as one-off processes; shipped with app code |


## Cloud Native
Cloud Native is the architecture for assembling cloud-based components in a way that is optimized for the cloud environment. It's not about the servers — it's about the **services**.

### Three Pillars
- **Container packaged** — Application and processes run as isolated units
- **Dynamically managed** — Centrally orchestrated (e.g., Kubernetes, Apache Mesos)
- **Microservices-oriented** — Small, focused applications composable via service endpoints (e.g., REST)

!!! info "CNCF"
    Cloud Native Computing Foundation — Industry standard to advance cloud-native usage, built on open-source projects. Started with Kubernetes.


## Containerisation
OS-level virtualisation. Containers share the filesystem, kernel, and memory, while providing isolated user space.

### Advantages
1. More cloud apps on the same hardware (packs things more tightly)
2. Higher runtime performance
3. Faster startup (OS already running, I/O resources and packages already available)

!!! note
    **Container Management** orchestrates computing, networking, and storage for containerised workloads. Kubernetes (k8s) is the standard.


## Virtual Server
A virtual server is part of a physical server that's isolated by software from other virtual servers on the same physical server.

| Term | Definition |
|------|------------|
| **Host Server** | The physical server |
| **Guests** | The virtual servers running on the host |
| **Hypervisor** | Responsible for isolating guests and scheduling requests to hardware |


## Amazon Web Services (AWS)
AWS is a platform of web services offering solutions for computing, storing, and networking at different layers of abstraction. Used to host websites, run enterprise applications, and mine large amounts of data.


## Continuous Delivery
Continuous Delivery is the ability to get changes of all types — including new features, configuration changes, bug fixes, and experiments — into production (or into the hands of users) safely and quickly in a sustainable way.


## OneOps
OneOps is a Cloud Application Lifecycle Management Tool — your own PaaS. Abstracts the application from a specific cloud, and allows you to design and manage applications throughout their lifecycle on cloud platforms of your choice.

| Term | Definition |
|------|------------|
| **Assembly** | Defines the architecture and design of the application running in the cloud |
| **Platform** | Building blocks in an assembly; defines a part of the assembly |
| **Pack** | Templates used when creating a platform, from a Pack Source (a.k.a. Circuits) |
| **Components** | Building blocks of a platform |
