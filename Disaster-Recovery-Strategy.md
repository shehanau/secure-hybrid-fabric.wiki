# Universal SD-WAN Hub-and-Spoke Hybrid Failover

A modern, vendor-agnostic SD-WAN solution that provides intelligent, resilient connectivity across hybrid environments.

Continuously monitor **all available WAN transports** in real time:

- **Primary**: MPLS  
- **Secondary**: Broadband / Fibre  
- **Wireless**: 5G / Cellular  
- **Satellite**: Starlink  

**Architecture**: Hub-and-Spoke (Central Hub ↔ Multiple Branches)

---

## How Intelligent Failover Works

```mermaid
flowchart TD
    Hub[" Central Hub<br/>HQ / Data Center / Cloud<br/>SD-WAN Controller"]

    subgraph Spokes [" Branch & Remote Sites"]
        S1["**Spoke 1**<br/>Branch A<br/>MPLS + Broadband + 5G + Starlink"]
        S2["**Spoke 2**<br/>Branch B<br/>MPLS + 5G + Fibre"]
        S3["**Spoke 3**<br/>Remote Site<br/>MPLS + Starlink + 5G"]
    end

    Monitor["📡 Real-time Monitoring Engine<br/>Latency • Jitter • Packet Loss • Throughput"]

    Hub <--> S1
    Hub <--> S2
    Hub <--> S3

    S1 --> Monitor
    Monitor -->|Primary Link Degraded| Failover[" Intelligent Path Selection<br/>Dynamic Best Path Algorithm"]
    Failover --> Paths["Available Paths<br/> 5G • Broadband •  Starlink"]
    Paths --> SDWAN[" Encrypted SD-WAN Overlay<br/>Application-Aware Routing"]
    
    SDWAN --> QoS["QoS & Policy Enforcement<br/>Voice • Video • SaaS • Critical Apps"]
    QoS --> Performance["Performance Monitoring & Validation"]

    Performance -->|Primary Recovered| Failback["Automatic Failback"]
    Performance -->|Primary Unstable| SDWAN

    style Hub fill:#1e3a8a, color:#fff, stroke:#60a5fa, stroke-width:3px
    style Monitor fill:#312e81, color:#fff
    style Failover fill:#7c3aed, color:#fff
    style Paths fill:#22d3ee, color:#1e2937
    style SDWAN fill:#0ea5e9, color:#fff
    style QoS fill:#8b5cf6, color:#fff
    style Performance fill:#10b981, color:#fff
    style Spokes fill:#f8fafc, stroke:#64748b