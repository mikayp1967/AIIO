# AI Infrastructure

## AI Infrastructure Components

- **Compute** - CPUs, GPUs and DPUs.
- **Networking** - Connects servers, GPUs and storage.
- **Storage** - Holds datasets, models and checkpoints.
- **Management Software** - Orchestrates and monitors workloads.
- **Power & Cooling** - Keeps infrastructure running reliably.

### Compute Components

- **CPU**
  - Runs operating systems and application logic.

- **GPU**
  - Performs AI training and inference.
  - Primary accelerator for AI workloads.

- **DPU**
  - Offloads networking, storage and security tasks.
  - Frees CPU resources for applications and AI.

### AIIO Exam Perspective

```text
CPU = General Compute

GPU = AI Compute

DPU = Infrastructure Processing
```

---

## AI Training Infrastructure Requirements

### Small AI Workloads

- Single GPU.
- Minimal networking requirements.

Examples:
- Learning AI.
- Small models.
- Development environments.

### Medium AI Workloads

- Multiple GPUs.
- Faster storage and networking become important.

Examples:
- Enterprise AI applications.
- Computer vision systems.

### Large AI Workloads

- Many GPUs across multiple servers.
- High-speed networking.
- High-performance storage.

Examples:
- LLMs.
- Foundation models.

### AIIO Exam Perspective

```text
Bigger Model
      ↓
More GPUs
More Memory
Faster Networking
More Storage
```

---

## Scaling AI Infrastructure

### Scale Up (Vertical Scaling)

Add resources to an existing server.

Examples:
- More GPUs.
- More Memory.

```text
1 GPU → 4 GPU → 8 GPU
```

### Scale Out (Horizontal Scaling)

Add more servers.

```text
1 Server → Many Servers
```

### AIIO Exam Perspective

```text
Scale Up  = Bigger Server

Scale Out = More Servers
```

---

## AI Networking

### Networking Requirements

- High bandwidth.
- Low latency.
- Scalability.
- Reliability.

### Network Technologies

- **Ethernet**
  - Standard data centre networking.

- **TCP/IP**
  - Fundamental communication protocol.

- **RDMA**
  - Direct memory access between systems.
  - Reduces latency and CPU overhead.

- **InfiniBand**
  - Very low latency and high bandwidth.
  - Common in large AI clusters.

- **NVLink**
  - High-speed GPU-to-GPU communication within a server.

- **Networking Summary** 
  - **NVLink 5:** High-speed GPU-to-GPU communication within a DGX GB200 rack.
  - **Compute Fabric:** Connects GPUs and compute nodes across racks using InfiniBand, supporting distributed AI training.
  - **In-Band:** Supports user access, cluster management services, software provisioning, NFS storage and external connectivity.
  - **Out-of-Band (OOB):** Provides dedicated, isolated access to hardware management interfaces, switches, servers and power infrastructure.

### AIIO Exam Perspective

```text
Ethernet   → General networking
RDMA       → Efficient data transfer
InfiniBand → AI/HPC networking
NVLink     → GPU-to-GPU communication
```

### Memory Aid

```text
AI Networking =
High Bandwidth +
Low Latency
```

---

## Data Centre Facilities

### Facility Requirements

- Power capacity.
- Cooling systems.
- Rack space.
- Floor space.
- Physical security.
- High-speed networking.
- Monitoring systems.

### Power and Cooling

- GPUs consume significant power.
- Higher power consumption creates more heat.
- AI clusters may require advanced air or liquid cooling.

Important terms:

- Power Draw
- Rack Density
- UPS
- Air Cooling
- Liquid Cooling
- Hot Aisle / Cold Aisle

### AIIO Exam Perspective

```text
More GPUs
     ↓
More Power
     ↓
More Heat
     ↓
More Cooling
```

---

## On-Premises vs Cloud

### On-Premises

Advantages:
- More control.
- Data stays local.
- Predictable long-term costs.

Challenges:
- High upfront cost.
- Slower scaling.

### Cloud

Advantages:
- Rapid deployment.
- Easy scaling.
- Access to latest GPUs.

Challenges:
- Ongoing operational costs.
- Less infrastructure control.

### AIIO Exam Perspective

```text
On-Prem = Control

Cloud = Flexibility
```

### Exam Memory Aid

```text
Need control?
→ On-Prem

Need flexibility?
→ Cloud
```
