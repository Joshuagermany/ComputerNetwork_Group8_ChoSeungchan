<div align="center">
  <h1>🚀 Achieving Deterministic Latency and High Reliability in Autonomous Driving Networks</h1>
  <p><b>A Technical Deep Dive into TSN, DetNet, and URLLC Integration</b></p>
</div>

Welcome to the technical blog for **Group 8's Computer Network Project**. In this article, we'll explore the architectural challenges of latency-critical networks and demonstrate how implementing **Time-Sensitive Networking (TSN)**, **Deterministic Networking (DetNet)**, and **Ultra-Reliable Low-Latency Communication (URLLC)** solves severe delay and jitter issues in autonomous vehicle environments.

---

## 🛑 Problem Space: Why "Best-Effort" Isn't Good Enough

In standard wired or wireless network environments, all packets are treated equally over a best-effort delivery mechanism. When applying these traditional paradigms to an **Autonomous Driving System** or high-speed vehicle platoons, two major problems arise:

1. **Unpredictable Latency and Jitter**: Critical control messages (e.g., emergency braking algorithms) are easily interrupted by large, bulky background data. In a baseline scenario without traffic shaping, our tests showed delay spikes of up to **148.63 μs** and severe jitter (**56.67 μs**) for critical traffic. In a high-speed vehicle platoon, a delay variation of mere microseconds can result in catastrophic multi-vehicle pile-ups.
2. **Vulnerability to Path Failures**: Even if a network has fast transmission capabilities, a single broken link or hardware failure immediately drops packets, causing a system collapse (e.g., 0.000m collision spacing). Traditional re-transmission mechanisms (like TCP) are too slow for real-time safety systems.

---

## 🛠️ Solutions Architecture & Mechanisms

To address these vulnerabilities, we engineered a network topology integrating three next-generation protocols.

### 1. Time-Sensitive Networking (TSN)
TSN transforms standard Ethernet into a deterministic medium. We applied **Time-Aware Shaping (TAS)**, which schedules specific time slots strictly reserved for **Critical Traffic**. Standard background traffic is transmitted only during the remaining gaps. 

### 2. Deterministic Networking (DetNet)
While TSN ensures constant latency, **DetNet** ensures uninterrupted delivery. By utilizing **Packet Replication** and sending identical traffic over redundant, disjoint paths, DetNet guarantees that even if an entire path fails natively, the alternate path seamlessly delivers the data with zero failover time.

### 3. URLLC Integration (Wireless Domain)
Wired backbone reliability is extended over the air via **URLLC (5G)**. This enables fleet-wide determinism, ensuring synchronized, near-simultaneous emergency response signals across multiple following vehicles.

---

## 📊 Simulation Results & Logical Deductions

We evaluated the performance of these technologies utilizing detailed network simulations. Below are the key comparisons between the Baseline environment and our TSN/DetNet implementation.

### Reduced Latency and Jitter for Critical Traffic
By evaluating the packet statistics, we noticed that applying TSN successfully locked the latency to a constant number, effectively nullifying the jitter.

| Metric | Baseline (No Shaping) | TSN Environment | Change Analysis |
| :--- | :--- | :--- | :--- |
| **Mean Delay** | 48.22 μs | 11.62 μs | **~75.9% Decrease** 📉 |
| **Max Delay** | 148.63 μs | 11.62 μs | **~92.2% Decrease** 📉 |
| **Std. Deviation** | 40.20 μs | 0 μs | **Nearly Eliminated** ✨ |
| **Jitter Std. Dev.** | 56.67 μs | 0.164 μs | **Nearly Eliminated** ✨ |

> **Deduction:** The delay for Critical Traffic in TSN was precisely locked to **11.62 μs**. The elimination of jitter confirms that delivery occurs with bounded, guaranteed latency.

### The Trade-off: Background Traffic Cost
In engineering, every optimization has a trade-off. To guarantee the success of the critical traffic, the best-effort background traffic performance had to be sacrificed.

| Metric | Baseline | TSN Environment | Impact |
| :--- | :--- | :--- | :--- |
| **Mean Delay** | 333.80 μs | 368.56 μs | Increased 📈 |
| **Max Delay** | 1,407.07 μs | 1,557.05 μs | Increased 📈 |

> **Trade-off Analysis:** By dedicating strict time slots for Critical Traffic, Background Traffic is constrained. However, for a vehicle's local topology, delaying non-essential data (like infotainment streams) to guarantee the delivery of emergency braking commands is an undeniable necessity.

### Path Failure Resiliency (TSN + DetNet)
A highly critical environment must survive hardware failures. We simulated a path failure occurring while vehicles were spaced at different distances.

* **TSN-only** without replication resulted in high collision rates (collapse) across all vehicle spacings (10m - 40m).
* **TSN + DetNet**, utilizing packet replication, yielded a **Safe** outcome with zero collisions at spacings of 20m and above.

---

## 🎬 Simulation Demonstrations

The visual representation of our experiments has been recorded. Click the links below to view the behavior of the network and the autonomous vehicles under various scenarios:

1. 🎥 **[Simulation 1: Baseline Network Environment](https://youtu.be/Hcc8-NwUkgU)**
2. 🎥 **[Simulation 2: Applying Time-Sensitive Networking (TSN)](https://youtu.be/c-Rmrz8-hHk)**
3. 🎥 **[Simulation 3: Path Failure in TSN-only (System Collapse)](https://youtu.be/q2o8VhuBMQg)**
4. 🎥 **[Simulation 4: Reliability Recovered via TSN + DetNet](https://youtu.be/PPr-cSg_Spk)**

---

## 🏁 Conclusion

Our project conclusively proves a functional division of control for building ultra-reliable systems:
1. **In-Vehicle TSN:** Focuses on minimizing latency and stabilizing jitter for immediate sensor-to-actuator control loops.
2. **DetNet Architecture:** Eliminates single points of failure via zero-delay path redundancy.
3. **Wireless URLLC:** Synchronizes the response fleet-wide to prevent chain-reaction pile-ups.

Together, these mechanisms transcend traditional computing limitations and lay the deterministic, fail-safe groundwork required for the next generation of autonomous driving.

---
*Developed by Compute Network Group 8 (Spring 2026).*
*(Names: 전남규, 전예규, 조석호, 조승찬)*
