# Architecture Diagrams — TrackNTrace

High-level Mermaid diagrams illustrating TrackNTrace's preventive maintenance lifecycle and role interactions.

## 1. Preventive Maintenance Lifecycle

```mermaid
flowchart LR
    SCHED["Scheduling"] --> ASSIGN["Task Assignment"]
    ASSIGN --> EXEC["Field Execution"]
    EXEC --> HIST["Service History"]
    HIST --> REPORT["Maintenance Reporting"]
```

## 2. Role Interaction Overview

```mermaid
flowchart TD
    OM["Operations Manager<br/>(Schedules · Oversight · Reports)"] --> P["TrackNTrace Platform<br/>(Role-Based Dashboards)"]
    FS["Field Staff<br/>(Assigned Tasks · Completion Updates)"] --> P
    P --> DATA["Task Tracking &<br/>Service History"]
```

## Related Documentation

- [System Architecture](../documentation/SYSTEM_ARCHITECTURE.md)
- [Maintenance Workflows](../documentation/MAINTENANCE_WORKFLOWS.md)
- [User Roles](../documentation/USER_ROLES.md)
