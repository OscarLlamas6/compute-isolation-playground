# 09 — eBPF 🔴🔵

Programmable Linux kernel extension — safely run sandboxed programs in the kernel without writing a kernel module. The foundation of modern container networking (Cilium), runtime security (Falco, Tetragon), and observability (Pixie, bpftrace).

**Category prerequisites:** 01-linux-primitives (especially cgroups v2 and LSM), 11-workload-networking (for XDP/TC context)
**Core kernel features:** BPF verifier, JIT compiler, BPF maps, `bpf(2)` syscall, kprobes, tracepoints

## Subfolders

| # | Topic | Level |
|---|-------|-------|
| [00-fundamentals](00-fundamentals/) | Verifier, JIT, maps, why it matters | 🔴 |
| [01-bpf-program-types](01-bpf-program-types/) | kprobe, tracepoint, XDP, TC, socket, cgroup | 🔴 |
| [02-bpf-maps](02-bpf-maps/) | hash, array, ringbuf, LRU maps | 🔴 |
| [03-bpf-helpers](03-bpf-helpers/) | Kernel helper functions | 🔴 |
| [04-libbpf](04-libbpf/) | C library for BPF programs | 🔴 |
| [05-bpftrace](05-bpftrace/) | High-level BPF scripting language | 🔴 |
| [06-bcc-tools](06-bcc-tools/) | BPF Compiler Collection | 🔴 |
| [07-bpftool](07-bpftool/) | Inspect and manage BPF programs | 🔴 |
| [08-xdp-express-data-path](08-xdp-express-data-path/) | Kernel networking bypass | 🔵 |
| [09-tc-hooks](09-tc-hooks/) | Traffic control hooks | 🔴 |
| [10-cgroup-bpf](10-cgroup-bpf/) | Per-cgroup BPF — container-aware policies | 🔴 |
| [11-lsm-bpf](11-lsm-bpf/) | Security policy with BPF + LSM hooks | 🔵 |
| [12-cilium-internals](12-cilium-internals/) | How Cilium uses eBPF for CNI + security | 🔵 |
| [13-falco-internals](13-falco-internals/) | How Falco uses eBPF for runtime security | 🔵 |
| [14-tetragon](14-tetragon/) | eBPF-based security observability | 🔵 |
| [15-pixie](15-pixie/) | eBPF-based observability for Kubernetes | 🔵 |
| [16-ebpf-for-container-networking](16-ebpf-for-container-networking/) | veth, tc redirect, XDP in container context | 🔵 |
