# AI Operations

## AI Data Centre Management and Monitoring

### Monitoring

- Tracks the health and performance of AI infrastructure.
- Helps identify bottlenecks and failures.
- Ensures efficient resource utilisation.

### Management

- Configures and maintains compute, storage and networking resources.
- Supports capacity planning and system reliability.

### AIIO Exam Perspective

```text
Monitor → Detect Problems

Manage → Maintain Operations
```

---

## AI Cluster Orchestration and Job Scheduling

### Cluster Orchestration

- Manages AI workloads across multiple servers.
- Allocates resources such as GPUs, CPUs and memory.
- Automates deployment and scaling.

Examples:
- Kubernetes
- NVIDIA AI Enterprise

### Job Scheduling

- Determines when and where workloads run.
- Ensures efficient use of available resources.
- Prevents GPU resources from sitting idle.

### AIIO Exam Perspective

```text
Orchestration = Managing Resources

Scheduling = Assigning Work
```

### Memory Aid

```text
Orchestrator decides where.

Scheduler decides when.
```

---

## GPU Monitoring

### Key Metrics

- **Utilisation**
  - Percentage of GPU resources being used.

- **Memory Usage**
  - Amount of GPU memory consumed.

- **Temperature**
  - Helps detect thermal issues.

- **Power Consumption**
  - Tracks energy usage.

- **GPU Health**
  - Identifies hardware or performance issues.

### Why It Matters

- Maximises GPU efficiency.
- Prevents bottlenecks.
- Helps avoid overheating and failures.

### AIIO Exam Perspective

```text
Low Utilisation
    ↓
Wasted GPU Resources

High Temperature
    ↓
Potential Performance Issues
```

### Memory Aid

```text
Monitor:

Utilisation
Memory
Temperature
Power
```

---

## Virtualising Accelerated Infrastructure

### Purpose

- Allows multiple workloads or users to share the same physical GPU resources.
- Improves hardware utilisation and flexibility.

### Benefits

- Better resource efficiency.
- Easier workload isolation.
- Supports multi-tenant environments.

### Considerations

- Performance overhead may occur.
- Resource allocation must be managed carefully.
- Not all workloads benefit equally from virtualisation.

### AIIO Exam Perspective

```text
Physical GPU
      ↓
Shared Across Multiple Users or Workloads
```

### Memory Aid

```text
Virtualisation =
Better Utilisation
+
Greater Flexibility
```

---

## Summary

```text
Management  → Keep infrastructure running

Monitoring  → Measure performance and health

Orchestration → Manage cluster resources

Scheduling  → Assign work to resources

GPU Metrics → Utilisation, Memory, Temperature, Power

Virtualisation → Share GPU resources efficiently
```
