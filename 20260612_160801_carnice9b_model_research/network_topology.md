# Host & Network Topology: Worlock Bare-Metal

This document details the hardware layout, local endpoints, and network connections for the `worlock` server hosting the Hermes Agent.

---

## 1. Network Topology Diagram

![Network Topology Diagram](../diagrams/network_topology.png)

---

## 2. Infrastructure Inventory

### Host Hardware
*   **CPU**: AMD Ryzen 9 5950X (16 cores, 32 threads), 125 GiB System Memory.
*   **Dual GPUs**:
    *   **NVIDIA RTX 5080** (~16 GB VRAM) — Secondary model target.
    *   **NVIDIA RTX 3080** (~10 GB VRAM) — Configured via `OLLAMA_SCHED_SPREAD`.

### Software Stack & Processes
*   **Hermes Agent**: Running locally inside Python 3.12 `.venv`.
*   **Ollama Server**: Bound to local address `127.0.0.1:11434` (external access blocked).
*   **Git Remotes**:
    *   `origin`: Points upstream to `NousResearch/hermes-agent`.
    *   `private`: Points to the local network push backup `danindiana/hermes-agent-worlock`.

### Networking
*   **Interface**: Local Ethernet LAN connection via interface `enp9s0` (IP: `192.168.1.85`).
*   **VPN**: VPN tunneling managed via `wgpia0` Private Internet Access client.
