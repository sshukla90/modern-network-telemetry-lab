# 📡 Modern Network Telemetry Lab

A practical, reproducible lab that demonstrates **modern network telemetry**
using streaming telemetry instead of legacy SNMP.

This repository documents the design and setup of a small Containerlab-based
network running Cisco routers, exporting telemetry via **gNMI**, and preparing
the ground for ingestion into **Prometheus** and visualization with **Grafana**.

The focus of this project is **how telemetry actually flows** — from network
devices to collectors — rather than pre-built dashboards.

---

## Scope of This Project

This lab is intentionally scoped to:

- Simulate real network devices using Containerlab
- Enable and validate **gNMI-based streaming telemetry**
- Collect interface and system metrics
- Prepare telemetry data for time-series storage
- Serve as a reference implementation for further observability work

---

## Lab Topology (Containerlab)

The lab consists of two Cisco routers acting as telemetry sources and a single
Linux-based collector node.

The topology is minimal by design to keep telemetry flows easy to observe,
debug, and extend.


::contentReference[oaicite:0]{index=0}


### Logical Topology

          ┌──────────────────┐
          │  Telemetry       │
          │  Collector       │
          │  (Linux)         │
          └─────────┬────────┘
                    │ gNMI / HTTP
                    │
        ┌───────────┴───────────┐
        │                       │
┌───────┴───────┐        ┌──────┴───────┐
│    R1         │────────│  R2  (IOS-XE)  │
│ (IOS-XE)      │ L3     │                │
└────────────────┘       └────────────────┘


---

## Nodes

| Node | Type | Description |
|-----|------|------------|
| r1 | Cisco IOS-XE | Primary telemetry source |
| r2 | Cisco IOS-XE | Secondary telemetry source |
| collector | Linux | Telemetry collection and export |

---

## Technology Overview

- **Containerlab**  
  Used to orchestrate and manage the lab topology

- **Cisco IOS-XE (container image)**  
  Provides realistic routing and telemetry behavior

- **gNMI**  
  Streaming telemetry protocol over gRPC

- **Telegraf / gNMIc**  
  Telemetry collection and processing

- **Prometheus**   
  Time-series storage for telemetry metrics

- **Grafana** 
  Visualization and dashboards

---

## Repository Structure

modern-network-telemetry-lab/
├── README.md
├── lab/
│ ├── topology.clab.yaml
│ ├── configs/
│ │ ├── r1.cfg
│ │ └── r2.cfg
│ └── README.md



---

## Containerlab Topology Definition

**File:** `lab/topology.clab.yaml`

```yaml
name: telemetry-lab

topology:
  nodes:
    r1:
      kind: cisco_xe
      image: cisco/ios-xe:latest
      startup-config: configs/r1.cfg

    r2:
      kind: cisco_xe
      image: cisco/ios-xe:latest
      startup-config: configs/r2.cfg

    collector:
      kind: linux
      image: ghcr.io/telemetry-lab/collector:latest

  links:
    - endpoints: ["r1:Gi0/0", "r2:Gi0/0"]
    - endpoints: ["r1:Gi0/1", "collector:eth1"]

Running the Lab

cd lab
containerlab deploy -t topology.clab.yaml


containerlab inspect -t topology.clab.yaml
