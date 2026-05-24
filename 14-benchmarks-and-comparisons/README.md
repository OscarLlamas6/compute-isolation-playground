# 14 — Benchmarks and Comparisons 🟡🔴

Data-driven understanding of the tradeoffs between isolation technologies. Startup time, memory overhead, CPU cost, network throughput, storage I/O, and density — all benchmarked side by side.

**Category prerequisites:** All isolation categories (02–13) — this category synthesizes everything
**Core kernel features:** perf, eBPF for profiling, cgroups for resource accounting

## Subfolders

| # | Topic | Level |
|---|-------|-------|
| [00-fundamentals](00-fundamentals/) | What to measure and why | 🟡 |
| [01-startup-time-comparison](01-startup-time-comparison/) | Container vs microVM vs VM vs unikernel | 🟡 |
| [02-memory-overhead-comparison](02-memory-overhead-comparison/) | RSS, PSS, shared memory per technology | 🟡 |
| [03-cpu-overhead-comparison](03-cpu-overhead-comparison/) | Virt overhead, VMEXIT cost | 🔴 |
| [04-network-throughput-comparison](04-network-throughput-comparison/) | iptables vs eBPF vs DPDK | 🔴 |
| [05-storage-io-comparison](05-storage-io-comparison/) | overlayfs vs raw vs virtiofs | 🔴 |
| [06-density-comparison](06-density-comparison/) | Workloads per host | 🟡 |
| [07-security-posture-matrix](07-security-posture-matrix/) | Isolation level vs attack surface | 🟡 |
| [08-oci-runtime-benchmark](08-oci-runtime-benchmark/) | runc vs crun vs youki | 🔴 |
| [09-choosing-the-right-isolation](09-choosing-the-right-isolation/) | Decision tree: when to use what | 🟡 |
| [10-real-world-architectures](10-real-world-architectures/) | How AWS/GCP/Cloudflare use each | 🔴 |
