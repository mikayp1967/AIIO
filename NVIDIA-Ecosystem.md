# Additional NVIDIA AI Ecosystem Components

## DCGM (Data Center GPU Manager)

- GPU monitoring and health management platform.
- Collects GPU telemetry and diagnostics.
- Integrates with orchestration and scheduling tools.

Use cases:
- GPU utilisation monitoring.
- Temperature monitoring.
- Health checks and alerting.

## NVSM (NVIDIA System Management)

- System monitoring and management for DGX systems.
- Tracks hardware health across servers and components.
- Used for troubleshooting and root-cause analysis.

## NGC (NVIDIA GPU Cloud)

- Catalog of AI containers, models and software.
- Provides pre-configured environments for AI workloads.

Use cases:
- Pre-trained models.
- CUDA containers.
- AI development environments.

## Triton Inference Server

- Platform for serving AI models in production.
- Supports multiple AI frameworks.
- Optimises inference workloads.

Use cases:
- Deploying trained models.
- High-throughput inference services.

## MONAI

- Open-source medical imaging framework.
- Built on PyTorch.
- Designed for healthcare AI applications.

Use cases:
- Medical image classification.
- Segmentation.
- Tumour detection.

## Kubeflow

- Kubernetes-based MLOps platform.
- Manages AI pipelines and workflows.
- Supports experiment tracking and model deployment.

Use cases:
- End-to-end ML workflows.
- Automated AI pipelines.
- Multi-team AI platforms.

## MLflow

- MLOps platform focused on experiment tracking and model lifecycle management.

Use cases:
- Tracking training runs.
- Managing model versions.
- Comparing experiments.

## NVIDIA GPU Operator

- Kubernetes operator for NVIDIA GPUs.
- Automates deployment and management of GPU software components.

Use cases:
- Kubernetes AI clusters.
- GPU enablement and lifecycle management.

## NVIDIA Base Command

- Platform for managing AI infrastructure and workloads.
- Supports job execution, monitoring and resource management.

Use cases:
- DGX environments.
- AI team collaboration.
- Managed AI clusters.

## Magnum IO

- Software stack for high-performance GPU I/O and communication.
- Helps GPUs communicate efficiently with storage and networks.

Use cases:
- Large-scale distributed training.
- Multi-node GPU clusters.

## AIIO Exam Perspective

```text
DCGM         → GPU Monitoring

NVSM         → DGX/System Health

NGC          → Models & Containers

Triton       → Inference Serving

MONAI        → Medical AI

Kubeflow     → MLOps Pipelines

MLflow       → Experiment Tracking

GPU Operator → Kubernetes GPU Management

Base Command → AI Infrastructure Management

Magnum IO    → High-Speed GPU Communication
```

## Additional NVIDIA Technologies

### GPUDirect RDMA

- Allows devices to communicate directly with GPU memory.
- Reduces CPU involvement and latency.
- Common in large distributed training clusters.

### BlueField DPU

- NVIDIA's DPU platform.
- Offloads networking, storage and security tasks from CPUs.

### Transformer Engine

- Hopper/Blackwell feature for accelerating transformer models.
- Uses lower-precision formats such as FP8 to improve performance and efficiency.

### NDR InfiniBand

- High-performance InfiniBand networking.
- Used in DGX SuperPOD and large AI clusters.

### DGX SuperPOD

- Reference architecture combining DGX systems, networking and management software.
- Designed for large-scale AI training.

### Jetson

- Edge AI platform.
- Deploys AI close to sensors and devices.
- Common in robotics and autonomous systems.

### DeepStream

- Framework for AI-powered video analytics.
- Used for processing video streams at scale.

### Nsight Systems

- Performance analysis and profiling tool.
- Used by developers to investigate application performance.

### CUDA-X Libraries

- Collection of GPU-accelerated libraries.
- Includes cuDNN, NCCL, cuBLAS and others.

### AIIO Exam Perspective

```text
Jetson          → Edge AI

BlueField       → DPU

GPUDirect RDMA  → Fast GPU communication

NDR InfiniBand  → AI networking

Transformer Eng → Faster LLM training/inference

DGX SuperPOD    → Large AI clusters

DeepStream      → Video analytics

Nsight          → Performance analysis
```

