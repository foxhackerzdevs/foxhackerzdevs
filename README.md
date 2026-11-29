# 🦊 Fox Hackerz

<div align="center">

### Cybersecurity • Automation • Developer Tools

*Build. Break. Secure.*

<br>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-000000?style=for-the-badge\&logo=linux)
![Security](https://img.shields.io/badge/Security-Focused-red?style=for-the-badge)
![Open Source](https://img.shields.io/badge/Open%20Source-Projects-blue?style=for-the-badge)

</div>

---

## 🚀 About

Fox Hackerz is a GitHub profile focused on cybersecurity, automation, cryptography, networking, and developer tools.

The goal is simple:

* 🔐 Build secure software
* ⚡ Keep it fast
* 🛠️ Keep it practical
* 📦 Keep it portable

No unnecessary complexity.

No overengineering.

Just tools that work.

---

## ⚡ Featured Projects

### 🛡️ stverify

Zero-bloat parallel cryptographic signer and integrity verifier for `.safetensors` model weights in Confidential GPU enclaves.

* Zero-bloat static binary in pure Rust (Ed25519 + SHA-256)
* Parallel multi-shard streaming with Rayon for 70B–405B+ parameter LLMs
* Signed canonical manifest detects modified, missing, or injected rogue shards
* Minimal `FROM scratch` container (~1.5 MB) for Kubernetes init-container gates

**Repository:** https://github.com/foxhackerzdevs/stverify  
**crates.io:** https://crates.io/crates/stverify
**Releases:** https://github.com/foxhackerzdevs/stverify/releases

---

### ⚡ enclave-xdp

Zero-copy eBPF/XDP pod egress guard & RoCEv2 (UDP/4791) anomaly monitor for sovereign AI factories and multi-tenant GPU enclaves.

* Driver-level XDP hook parsing RoCEv2 InfiniBand BTH headers at line rate
* In-kernel LPM Trie CIDR allowlist (`BPF_MAP_TYPE_LPM_TRIE`) for cluster/KMS subnets
* Blocks unauthorized raw RDMA Write/Read opcodes (`0x06..0x14`) across tenant boundaries
* Zero-copy ring buffer streaming structured JSON alerts to userspace
* Pure Go CLI (`cilium/ebpf`) with built-in Prometheus metrics server (`:9090/metrics`)
* Kubernetes DaemonSet manifest for bare-metal & confidential GPU worker nodes

**Repository:** https://github.com/foxhackerzdevs/enclave-xdp  
**pkg.go.dev:** https://pkg.go.dev/github.com/foxhackerzdevs/enclave-xdp  
**Container Registry:** https://github.com/foxhackerzdevs/enclave-xdp/pkgs/container/enclave-xdp  
**Releases:** https://github.com/foxhackerzdevs/enclave-xdp/releases

---

### 🛡️ spdm-attest

Hardware-rooted PCIe SPDM 1.2/1.3 measurement quote and responder certificate verifier for Confidential GPU enclaves.

* Driver-level & PCIe DOE SPDM 1.2/1.3 wire-format decoder and validator
* Cryptographic quote verification with NIST P-384, P-256, and Ed25519 signatures
* Validates X.509 / DICE certificate chains up to trusted manufacturer Root CAs
* Enforces initiator replay protection nonces and golden PCR/firmware baseline manifests
* Generates synthetic mock attestation evidence for reproducible local testing and CI/CD

**Repository:** https://github.com/foxhackerzdevs/spdm-attest  
**crates.io:** https://crates.io/crates/spdm-attest  
**Releases:** https://github.com/foxhackerzdevs/spdm-attest/releases

---

### ☸️ sovereign-ai-guard

Unified Kubernetes Helm v3 deployment stack composing `spdm-attest` (Layer 1/2), `enclave-xdp` (Layer 3), and `stverify` (Layer 4) for confidential GPU clusters.

* Sequential `initContainer` boot gates: hardware SPDM quote verification followed by parallel Ed25519 `.safetensors` verification
* Host-network `enclave-xdp` DaemonSet with Prometheus `:9090/metrics` scrape annotations
* Automated CI validating Helm charts (`helm lint --strict`, `kubeconform`) and end-to-end gate smoke tests

**Repository:** https://github.com/foxhackerzdevs/sovereign-ai-guard  
**OCI Helm Chart:** https://github.com/foxhackerzdevs/sovereign-ai-guard/pkgs/container/sovereign-ai-guard  
**Releases:** https://github.com/foxhackerzdevs/sovereign-ai-guard/releases

---

### 🔐 FoxPipe

Secure end-to-end encrypted Unix pipe communication.

No servers. No accounts. No setup.

**Repository:** https://github.com/foxhackerzdevs/FoxPipe
**PyPI:** https://pypi.org/project/foxpipe

---

### 📡 Packet Auditor

Real-time packet inspection with:

* IPv4 & IPv6 support
* TCP flag analysis
* BPF filtering
* Human-readable output

Think:

> tcpdump for humans.

**Repository:** https://github.com/foxhackerzdevs/packet-auditor
**PyPI:** https://pypi.org/project/packet-auditor

---

### 🔒 fox-vault

Minimalist file encryption CLI.

Built with:

* XChaCha20-Poly1305
* Argon2id
* Secure defaults

**Repository:** https://github.com/foxhackerzdevs/fox-vault

---

### ⚡ sshm

Instant SSH access without wrestling with large configuration files.

A faster, cleaner SSH workflow.

**Repository:** https://github.com/foxhackerzdevs/sshm

---

### 🔎 FoxScan

Lightweight reconnaissance toolkit.

Features:

* Port scanning
* HTTP header analysis
* Service discovery

**Repository:** https://github.com/foxhackerzdevs/FoxScan

---

### 🖼️ pinlock-img

Authenticated PNG vault.

Hide encrypted information inside ordinary images.

**Repository:** https://github.com/foxhackerzdevs/pinlock-img

---

### 🛡️ Cryptify

Multi-layer encryption and system protection toolkit.

**Repository:** https://github.com/foxhackerzdevs/Cryptify

---

### 🔑 foxkey

Encrypted terminal TOTP 2FA manager — Argon2id + ChaCha20-Poly1305, otpauth:// import, encrypted backups.

**Repository:** https://github.com/foxhackerzdevs/foxkey

---

### 🥧 foxpi

High-precision terminal π explorer — Chudnovsky, Ramanujan, Machin, and BBP spigot algorithms.

**Repository:** https://github.com/foxhackerzdevs/foxpi

---

### 🖼️ stegofox

High-performance encrypted steganography CLI — hide encrypted payloads in PNG images via LSB embedding.

**Repository:** https://github.com/foxhackerzdevs/stegofox

---

### 📡 ebpf-visualizer

Real-time XDP/eBPF packet monitor — kernel-level capture in C, userspace visualization in Go.

**Repository:** https://github.com/foxhackerzdevs/ebpf-visualizer

---

### 🚀 remote-exec-server

Dependency-free remote command execution using only the Python standard library.

BusyBox-style symlink architecture — one client script acts as multiple remote commands.

**Repository:** https://github.com/foxhackerzdevs/remote-exec-server

---

## ⚡ Quick Start

Install popular tools directly from PyPI:

```bash
pip install foxpipe
pip install packet-auditor
```

---

## 🛠 Technology Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,linux,bash,git,github,vscode" />
</p>

### Areas of Interest

* Cryptography
* Networking
* Linux Systems
* Cybersecurity
* Secure Protocol Design
* CLI Applications
* Automation

---

## 🧠 Design Philosophy

> Security should not require complexity.

We prioritize:

* Clarity over cleverness
* Reliability over hype
* Security over convenience shortcuts
* Small tools that solve real problems

If a tool requires a 20-page manual, it's probably overbuilt.

---

## 🌐 Links

**GitHub:** https://github.com/foxhackerzdevs

**PyPI:** https://pypi.org/user/abhrankan/

---

## 🌐 Other Identities

### 🧮 Abhrankan-Chakrabarti

Mathematics, algorithms, numerical methods, computational science.

https://github.com/Abhrankan-Chakrabarti

---

### 🌑 abhrankan

Tor hidden services, ARGs, signal environments, experimental web projects.

https://github.com/abhrankan

---

<div align="center">

### 🦊 Join the Pack

Build. Break. Secure.

</div>
