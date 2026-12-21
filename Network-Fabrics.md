# NVIDIA DGX GB200 – Network Fabrics

## 1. Network Architecture
- DGX SuperPOD uses five logical networks, carried across four main physical network fabrics:
  - **NVLink 5:** High-speed GPU-to-GPU communication.
  - **Compute Fabric:** Connects GPUs and compute nodes using InfiniBand.
  - **Storage Fabric:** Provides high-speed access to storage systems.
  - **In-Band Management:** Handles cluster services and user access.
  - **Out-of-Band Management:** Dedicated infrastructure management and monitoring.

## 2. NVLink and Compute Fabric
- **NVLink 5:** Connects all 72 GPUs within a DGX GB200 rack, delivering up to 1.8 TB/s bandwidth per GPU.
- **Compute Fabric:** Uses InfiniBand to connect DGX systems and enable high-speed communication between GPUs across racks.
- Uses a leaf-spine architecture to provide low-latency connectivity.
- Can scale up to 16 Scalable Units (SUs), supporting up to 9,216 GPUs.

## 3. Storage and Ethernet Fabric
- Uses NVIDIA SN5600 and SN2201 Ethernet switches.
- Provides connectivity between compute nodes, storage appliances and management systems.
- Uses RoCE (RDMA over Converged Ethernet) to support high-bandwidth, low-latency storage communication.
- Designed to scale alongside the compute infrastructure.

## 4. Management Networks
- **In-Band:** Supports cluster management services, user access, NFS storage and external connectivity.
- **Out-of-Band (OOB):** Provides dedicated, logically isolated access to hardware management interfaces, switches, servers and power infrastructure.
- Separating these networks helps improve security and prevents management traffic from interfering with compute workloads.

## 5. External Connectivity
- NVIDIA recommends at least two 100GbE connections for connecting the SuperPOD to the customer's wider network.
- Uses eBGP for routing between the SuperPOD and external networks.
- Also integrates with the Building Management System (BMS) to support data centre operational infrastructure.

## Key Takeaways
- DGX SuperPOD uses multiple dedicated networks to separate GPU communication, storage, management and user traffic.
- InfiniBand handles high-performance compute networking, while Ethernet supports storage and management.
- NVLink provides extremely high-bandwidth communication between GPUs within a rack.
- The architecture is designed to scale to 9,216 GPUs across 16 Scalable Units.
- Network separation improves performance, scalability, security and manageability.

**Overall message:** NVIDIA's network architecture is designed to ensure that thousands of GPUs can communicate efficiently, access storage quickly and be managed securely, without different types of network traffic competing unnecessarily.
