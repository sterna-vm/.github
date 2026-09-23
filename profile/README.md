# Sterna

**Multi-hypervisor management, deduplicating backup, and cross-hypervisor VM migration platform.**

Sterna provides a lightweight Rust control plane (`sterna-server`), distributed data-plane transfer agents (`sterna-agent`), and out-of-process gRPC provider plugins to inventory, operate, back up, and migrate virtual machines across heterogeneous platforms — with minimal downtime and zero silent configuration loss.

> `Rust 2024` · `#![forbid(unsafe_code)]` · `rustls` (zero OpenSSL) · `gRPC / Protobuf` · `React 19 UI`

---

## Architecture Overview

```text
  Web UI (React 19) / CLI (sterna)
                │  HTTPS / SSE / OpenAPI 3.1
                ▼
         sterna-server (Control Plane)
         ├── gRPC Plugins (UDS / TCP) ──► Proxmox VE · VMware · XCP-ng · KubeVirt · Nutanix AHV
         └── mTLS AgentHub (:9442)    ──► sterna-agent ◄── Direct Data Plane ──► sterna-agent
```

* **Control / data plane separation**: disk bytes never transit through `sterna-server` — transfers stream directly between agents or target storage.
* **Pluggable hypervisor drivers**: each hypervisor runs as an isolated gRPC plugin (`proto/plugin.proto`).
* **Deduplicating backup & CoW restore**: bounded FastCDC / BLAKE3 / zstd / AEAD pipeline with POSIX reflink/WORM, S3 Object Lock, SOBR tiering, GFS retention, and Instant VM Recovery.
* **Explicit conversion reporting**: every cross-hypervisor translation produces a `ConversionReport` (`Info`, `Warning`, `Loss`, `Blocker`).

---

## Repositories

| Repository | Role |
|---|---|
| [`sterna`](https://github.com/sterna-vm/sterna) | Core control plane (`sterna-server`), data-plane agent (`sterna-agent`), CLI, engine, backup engine, and embedded React UI |
| [`sterna-sdk`](https://github.com/sterna-vm/sterna-sdk) | Canonical domain model, Protobuf/gRPC contracts, `Provider` trait, mock provider, and plugin runtime |
| [`sterna-provider-proxmox`](https://github.com/sterna-vm/sterna-provider-proxmox) | Proxmox VE gRPC plugin (`PVEAPIToken`, native `/migrate`, HotAdd worker VM) |
| [`sterna-provider-vmware`](https://github.com/sterna-vm/sterna-provider-vmware) | VMware vSphere & ESXi gRPC plugin (REST + SOAP fallback, CBT, VDDK/HTTP, `OvfManager`) |
| [`sterna-provider-xcpng`](https://github.com/sterna-vm/sterna-provider-xcpng) | XCP-ng & XenServer gRPC plugin (XAPI JSON-RPC 2.0, 64 KiB CBT, VBD HotAdd, raw VDI stream) |
| [`sterna-provider-kubevirt`](https://github.com/sterna-vm/sterna-provider-kubevirt) | KubeVirt, OpenShift Virtualization & Harvester gRPC plugin (Controller Pod, Worker Jobs, CSI snapshots) |
| [`sterna-provider-nutanix`](https://github.com/sterna-vm/sterna-provider-nutanix) | Nutanix Prism Central & Element (AHV) gRPC plugin (v3/v2.0/v4, Image Service HTTPS, vDisk HotAdd, v4 CBT) |
| [`sterna-registry`](https://github.com/sterna-vm/sterna-registry) | Standalone OCI v2 artifact registry and air-gap bundler |
| [`sterna-helm`](https://github.com/sterna-vm/sterna-helm) | Kubernetes Helm chart |
| [`sterna-docs`](https://github.com/sterna-vm/sterna-docs) | Technical architecture, ADRs, API/Protobuf contracts, and development guides |
