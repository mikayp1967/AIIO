# Data Processing Units (DPUs)
 
- A DPU (Data Processing Unit) is a specialised processor for networking, storage and security tasks.
- It is usually a PCIe card installed in a server.
- A DPU is often described as a "computer on a card".
- Modern DPUs contain ARM CPUs, memory, networking hardware and accelerators.
- They run their own operating system independently of the host server.
- DPUs are an evolution of SmartNICs.
- DPUs handle infrastructure services and data movement.
 
## Why DPUs Exist
 
- Without a DPU, CPUs spend significant resources on networking and storage tasks.
- In AI clusters, this can reduce GPU utilisation.
- DPUs offload these tasks from the CPU.
- This helps keep expensive GPUs busy.
 
## Storage
 
- DPUs can access both local NVMe storage and networked storage.
- NVMe is a high-performance SSD protocol designed for PCIe and flash storage.
- NVMe avoids many limitations of older SATA-based storage systems.
 
## Networking
 
- DPUs accelerate high-speed networking (100G, 200G, 400G+).
- They commonly support RDMA (Remote Direct Memory Access).
- RDMA allows one server to read or write another server's memory with minimal CPU involvement.
- RDMA reduces latency, CPU overhead and memory copying.
 
## Security
 
- DPUs offload encryption and decryption (TLS, IPsec, VPNs).
- They can perform firewalling and access control.
- They help enforce network isolation and microsegmentation.
- They can provide secure boot and attestation capabilities.
 
## Exam Summary
 
- CPU = Control and applications
- GPU = AI computation
- DPU = Networking, storage and security offload
 
A DPU improves AI infrastructure by moving networking, storage and security processing away from the CPU, allowing more resources to be dedicated to AI workloads.



