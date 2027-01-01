# System Architecture — TrackNTrace

> **Abstraction Notice:** This diagram describes TrackNTrace's **high-level functional architecture** strictly from verified capabilities. Internal technology stack specifics, database schemas, private APIs, and hosting infrastructure are intentionally omitted.

---

## High-Level Functional Architecture

```mermaid
flowchart TD
    subgraph Users["Platform Users (1,000+ Across Hotels & Residential Societies)"]
        OM["Operations Managers"]
        FS["Field Staff"]
    end

    subgraph App["TrackNTrace Platform"]
        DASH["Role-Based Dashboards"]
        SCHED["Preventive Maintenance<br/>Scheduling Module"]
        TASK["Task Assignment &<br/>Tracking Module"]
        HIST["Service History<br/>Repository"]
        REP["Maintenance Reporting<br/>Module"]
    end

    OM --> DASH
    FS --> DASH
    DASH --> SCHED
    DASH --> TASK
    DASH --> REP
    SCHED --> TASK
    TASK --> HIST
    HIST --> REP
```

---

## Core Functional Flow

1. **Scheduling** defines recurring preventive maintenance expectations.
2. **Task Tracking** coordinates work between Operations Managers and Field Staff.
3. **Service History** captures completed work for ongoing operational traceability.
4. **Maintenance Reporting** aggregates task and history records into role-scoped operational visibility.
