# 04 — MicroVMs 🟡🔴

Lightweight VMs with millisecond startup times. The sweet spot between containers and full VMs — used in serverless (AWS Lambda, Fly.io) and secure multi-tenant workloads where kernel sharing is unacceptable.

**Category prerequisites:** 01-linux-primitives/00-fundamentals, 05-full-vms-and-hypervisors/01-kvm (conceptually)
**Core kernel features:** KVM (`/dev/kvm`), virtio, vhost, TAP devices

## Subfolders

| # | Topic | Level |
|---|-------|-------|
| [00-fundamentals](00-fundamentals/) | virtio, KVM engine, why faster than full VMs | 🟡 |
| [01-firecracker](01-firecracker/) | AWS's microVM, powers Lambda and Fargate | 🟡 |
| [02-firecracker-jailer](02-firecracker-jailer/) | seccomp + chroot wrapper for Firecracker | 🔴 |
| [03-cloud-hypervisor](03-cloud-hypervisor/) | Intel's microVM, powers Azure | 🔴 |
| [04-qemu-microvm](04-qemu-microvm/) | QEMU in minimal microvm machine type | 🔴 |
| [05-kata-containers](05-kata-containers/) | OCI container inside a microVM | 🟡 |
| [06-kata-with-firecracker](06-kata-with-firecracker/) | Kata + Firecracker backend | 🔴 |
| [07-kata-with-cloud-hypervisor](07-kata-with-cloud-hypervisor/) | Kata + Cloud Hypervisor backend | 🔴 |
| [08-lkvm-kvmtool](08-lkvm-kvmtool/) | Minimal KVM-based VM launcher | 🔴 |
| [09-microvm-nix](09-microvm-nix/) | Declarative microVMs with NixOS | 🔴 |
| [10-flintlock](10-flintlock/) | MicroVM management API by Weaveworks | 🔴 |
| [11-microvm-networking](11-microvm-networking/) | TAP devices, macvtap, CNI for microVMs | 🔴 |
| [12-microvm-benchmarks](12-microvm-benchmarks/) | Startup time, memory overhead, density | 🟡 |
