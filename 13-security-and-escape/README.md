# 13 — Security and Escape 🔴🔵

The security model of each isolation technology, known escape techniques (for educational purposes), and hardening guides. Understanding how isolation breaks is essential for building systems that hold.

**Category prerequisites:** All of 01-linux-primitives, 02-container-runtimes, 07-sandboxing
**Core kernel features:** seccomp-bpf, capabilities, LSM (AppArmor/SELinux/Landlock), user namespaces

## Subfolders

| # | Topic | Level |
|---|-------|-------|
| [00-fundamentals](00-fundamentals/) | Threat model per technology | 🔴 |
| [01-container-attack-surface](01-container-attack-surface/) | Kernel sharing is the core risk | 🔴 |
| [02-capabilities-hardening](02-capabilities-hardening/) | Drop all, add-back minimal | 🔴 |
| [03-seccomp-profiles](03-seccomp-profiles/) | Docker default profile, custom profiles | 🔴 |
| [04-apparmor-profiles](04-apparmor-profiles/) | Per-container AppArmor enforcement | 🔴 |
| [05-selinux-for-containers](05-selinux-for-containers/) | MCS labels, type enforcement | 🔴 |
| [06-rootless-deep-dive](06-rootless-deep-dive/) | User namespaces, /etc/subuid, newuidmap | 🔴 |
| [07-privileged-containers](07-privileged-containers/) | What --privileged actually means | 🔴 |
| [08-container-escape-techniques](08-container-escape-techniques/) | Lab: known CVEs, docker.sock, privileged | 🔵 |
| [09-vm-escape-concepts](09-vm-escape-concepts/) | VMX root, VMEXIT attacks, historical CVEs | 🔵 |
| [10-gvisor-security-model](10-gvisor-security-model/) | Why gVisor reduces attack surface | 🔴 |
| [11-kata-security-model](11-kata-security-model/) | VM boundary for each container | 🔴 |
| [12-wasm-security-model](12-wasm-security-model/) | Capability-based, WASI permissions | 🔴 |
| [13-supply-chain-attacks](13-supply-chain-attacks/) | Image poisoning, Dockerfile injection | 🔴 |
| [14-runtime-security-tools](14-runtime-security-tools/) | Falco, Tetragon, KubeArmor | 🔴 |
| [15-hardening-checklist](15-hardening-checklist/) | Per technology hardening guides | 🔴 |
