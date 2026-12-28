## 1. Project **Draft**
Highlighting a fast-moving current of air, while nodding to the blueprint-like nature of building data pipelines.

---
## "Must-Have" Features (The Core MVP)
To compete with Airflow, your engine must satisfy the absolute core principles of programmatic data orchestration:

- **Programmatic DAG Definition:** Users must be able to define Directed Acyclic Graphs (DAGs), tasks, and dependencies programmatically. Since your backend is Go, you can either support native Go DAG files (compiled or interpreted via an embedded engine) or allow users to define them in a highly readable, structured YAML schema that parses into Go structs.
    
- **Deterministic Scheduler Loop:** A robust scheduling engine that parses cron expressions, evaluates task dependencies, handles retries, and triggers executions based on time or upstream data events.
    
- **State & Logging Architecture:** A persistent metadata database layer (supporting PostgreSQL/SQLite out of the box) to track pipeline states, task histories, and execution logs.
    
- **Task Isolation (Executors):** At least two execution models:
    
    - _Local Executor:_ Runs tasks concurrently on the same machine using native **goroutines** or local OS processes.
        
    - _Container/Kubernetes Executor:_ Spins up ephemeral Docker containers or K8s pods to run heavy tasks, keeping the core orchestrator decoupled from the processing workloads.

---
## Core Improvements Over Apache Airflow
Airflow has accumulated a decade of architectural debt. By starting from scratch in Go, you can fundamentally fix its biggest structural flaws:

### Low Idle Resource Footprint
- **The Airflow Pain:** A minimal Airflow setup (Scheduler, Webserver, Worker, Database, Redis broker) easily idles at 2 to 4 GB of RAM before a single pipeline even runs.
    
- **The Go Win:** Compile your entire orchestrator down to a **single static binary**. A Go scheduler and web UI can easily idle at less than 100 MB of RAM, making it incredibly cheap to run on tiny cloud instances or edge devices.

### Sub-Millisecond Scheduling Latency
- **The Airflow Pain:** Airflow continuously parses Python files on a loop to discover DAGs. This creates a massive "scheduler tax"—tasks often sit in a `queued` state for several seconds or even minutes before executing.
    
- **The Go Win:** Go can parse configuration schemas and evaluate graph state-machines in microseconds. Use Go's native channels and mutexes to build an event-driven scheduler that fires tasks the exact millisecond their upstream dependencies clear.

### Dependency Hell Elimination
- **The Airflow Pain:** If DAG A needs `pandas==1.5` and DAG B needs `pandas==2.2`, managing conflicting Python dependencies on Airflow workers requires complex virtual environments, custom Docker images, or Kubernetes isolation.
    
- **The Go Win:** Since your orchestrator is a static binary, it doesn't care about runtime language environments. By heavily pushing containerized tasks (Docker/K8s) or isolated binary execution as the default workflow, you completely eliminate dependency conflicts on the host system.

---
## Features That Everyone Actually Wants
These are modern features that Airflow is trying to retroactively bolt on (e.g., in Airflow 3), but you can build them directly into your core foundation:

### Native Data Awareness (Dataset-Driven Scheduling)
Instead of just scheduling tasks by a clock (e.g., "Run every day at 2 AM"), make the orchestrator inherently data-aware. Tasks should trigger automatically when an upstream dataset changes—such as when a new file lands in an S3 bucket or a specific table is updated in a data warehouse.

### True Real-Time Progress & Live Log Streaming
Airflow's UI requires constant manual refreshing, and task logs are typically pulled from a file or cloud storage bucket only _after_ a chunk of execution finishes. Use WebSockets in your Go backend to stream live terminal outputs and real-time execution progress bars directly to a modern, responsive web dashboard.

### First-Class Out-of-the-Box Metrics
Data teams shouldn't have to configure complex StatsD daemons and Prometheus exporters just to see how long their pipelines are taking over time. Embed a clean, built-in time-series metrics engine directly into your application server to display historical run durations, failure rates, and bottleneck bottlenecks right out of the box.