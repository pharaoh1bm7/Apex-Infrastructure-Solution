# Apex-Infrastructure-Solution


<img width="1180" height="696" alt="image" src="https://github.com/user-attachments/assets/473425f7-a58b-4fc1-9ff0-33a49fdfc7b1" />

# Integrated Full-Mesh Enterprise Network Infrastructure

## 📌 Project Overview
This project demonstrates a high-availability, scalable enterprise network architecture designed to provide 100% connectivity and redundancy. It features a **Full-Mesh Core layer** connecting multiple geographic branches using dynamic routing and advanced Layer 3 switching logic.

## 🏗️ Network Topology
The architecture is built on a hierarchical model:
* **Core Layer:** 4 Cisco 2911 Routers connected in a Full-Mesh topology via Serial links to ensure zero downtime.
* **Distribution/Access Layer:** Multilayer Switches (3560) utilizing `no switchport` routed interfaces for efficient inter-VLAN routing.
* **Edge:** Diverse end-devices including PCs, Laptops, and Servers across different subnets.

## 🛠️ Technical Specifications
* **Routing Protocol:** OSPF (Open Shortest Path First) Area 0 for dynamic path selection and fast convergence.
* **Redundancy:** Full-Mesh Serial connectivity ensures that if any single link fails, traffic is automatically rerouted without packet loss.
* **Subnetting Strategy:** Optimized VLSM (Variable Length Subnet Masking) using `/30` masks for point-to-point links to prevent IP address overlapping and wastage.
* **Layer 3 Switching:** Distribution switches are configured as routers (Routed Ports) to enhance throughput and scalability.

## 🚀 Key Features
* **Zero Overlap Configuration:** Systematic IP distribution across all Serial and Gigabit interfaces.
* **Dynamic Convergence:** Real-time OSPF neighbor adjacency across the entire topology.
* **Redundant Pathing:** Multiple exit points for data packets, ensuring "High Availability" (HA).
* **Scalability:** The design allows for adding more branches or VLANs with minimal configuration changes.

## 💻 Sample Configuration (OSPF)
```bash
router ospf 1
 router-id 1.1.1.1
 network 10.10.10.0 0.0.0.255 area 0
 network 10.10.40.0 0.0.0.255 area 0
 log-adjacency-changes
