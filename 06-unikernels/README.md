# 06 — Unikernels 🔴🔵

Application + minimal OS kernel compiled into a single binary. No userspace/kernelspace boundary, no shell, no unused drivers. Extreme specialization yields extreme performance and a drastically reduced attack surface.

**Category prerequisites:** 05-full-vms-and-hypervisors (unikernels typically run on hypervisors), 02-container-runtimes (for comparison)
**Core kernel features:** Not Linux — unikernels replace the kernel. Runs on KVM/Xen/solo5.

## Subfolders

| # | Topic | Level |
|---|-------|-------|
| [00-fundamentals](00-fundamentals/) | Library OS concept, single address space | 🔴 |
| [01-mirageos](01-mirageos/) | OCaml-based, the OG unikernel | 🔴 |
| [02-unikraft](02-unikraft/) | POSIX-compatible, modular, active in 2026 | 🔴 |
| [03-osv](03-osv/) | Runs unmodified Linux apps as unikernels | 🔴 |
| [04-nanos](04-nanos/) | Go/Node/Python apps as unikernels | 🔴 |
| [05-ops-tool](05-ops-tool/) | CLI to build and run Nanos unikernels | 🔴 |
| [06-includeos](06-includeos/) | C++ unikernel | 🔴 |
| [07-unikernel-networking](07-unikernel-networking/) | virtio-net, DPDK, solo5 | 🔵 |
| [08-solo5](08-solo5/) | Minimal sandboxed execution for unikernels | 🔵 |
| [09-unikernels-vs-containers](09-unikernels-vs-containers/) | Immutability, debuggability, ecosystem | 🔴 |
| [10-unikernels-in-production](10-unikernels-in-production/) | Real use cases, Cloudflare Workers internals | 🔴 |
