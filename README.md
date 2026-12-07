# EIGRP-RIP
# EIGRP & RIP Redistribution with Manual Route Summarization Lab

## 📌 Overview
This project presents a simulated enterprise network topology in **Cisco Packet Tracer** combining **EIGRP** on the left side with **RIPv2** on the right side via **Route Redistribution**. The lab highlights **EIGRP's** advantages—including its lower Administrative Distance (**90**) compared to OSPF and its flat topology without requiring area divisions or heavy link-state databases—alongside interface-level **Manual Route Summarization** to keep routing tables compact.

---

## 🖼️ Network Topology
![image](image.png)

---

## 🛠️ What Was Implemented
* **Network Hardware & Cabling:** Built using **Cisco 2911 routers** (equipped with **HWIC-2T** serial interface cards for WAN links), **Cisco 2960 switches** for local access switching, and standard **PCs** as end devices. Used **Serial cables** for inter-router WAN links and **Copper Straight-Through cables** to connect routers to switches and switches to end devices.
* **EIGRP & RIPv2 Routing:** Configured **EIGRP** across the left side of the network and **RIPv2** across the right side. EIGRP was chosen over OSPF for its lower Administrative Distance (**90**) and simpler flat architecture without complex multi-area segmentation.
* **Route Redistribution (ASBR):** Configured **redistribution** between **EIGRP** and **RIP** on the **ASBR** router so routes from both routing domains are exchanged across the network.
* **Manual Route Summarization:** Applied interface-level EIGRP summarization (`ip summary-address eigrp`) on internal edge routers to aggregate local LAN subnets into summary routes before advertising them toward the core, reducing routing table size and update overhead.

---

## 📂 Configurations & Lab Files
* **Full Device Configurations:** If you want to check the detailed CLI configurations for all routers, you can view them in the separate configuration file here: 👉 [View Full Configurations](./config.txt)
* **Packet Tracer File:** The `.pkt` simulation file is hosted separately outside this repository.
