# 01 — Linux Primitives 🟢🟡🔴

The foundation of ALL container and isolation technologies. Namespaces, cgroups, capabilities, and seccomp are what every container runtime builds on. Understanding these is a prerequisite for everything else in this repository.

**Category prerequisites:** None — start here.
**Core kernel features:** `clone(2)`, `unshare(2)`, `setns(2)`, cgroups v1/v2, `prctl(2)`, seccomp BPF

## Subfolders

| # | Topic | Level |
|---|-------|-------|
| [00-fundamentals](00-fundamentals/) | Kernel primitives, why they matter | 🟢 |
| [01-linux-namespaces-overview](01-linux-namespaces-overview/) | All 8 namespace types | 🟢 |
| [02-mnt-namespace](02-mnt-namespace/) | Filesystem isolation | 🟡 |
| [03-pid-namespace](03-pid-namespace/) | Process tree isolation | 🟡 |
| [04-net-namespace](04-net-namespace/) | Network stack isolation | 🟡 |
| [05-ipc-namespace](05-ipc-namespace/) | IPC isolation | 🟡 |
| [06-uts-namespace](06-uts-namespace/) | Hostname/domain isolation | 🟡 |
| [07-user-namespace](07-user-namespace/) | UID/GID mapping, rootless | 🟡 |
| [08-cgroup-namespace](08-cgroup-namespace/) | Cgroup namespace | 🟡 |
| [09-time-namespace](09-time-namespace/) | Clock isolation (Linux 5.6+) | 🔴 |
| [10-cgroups-v1](10-cgroups-v1/) | Resource limits v1 | 🟡 |
| [11-cgroups-v2](11-cgroups-v2/) | Unified hierarchy | 🟡 |
| [12-linux-capabilities](12-linux-capabilities/) | Breaking down root privileges | 🟡 |
| [13-seccomp](13-seccomp/) | Syscall filtering | 🟡 |
| [14-seccomp-bpf](14-seccomp-bpf/) | Syscall filtering with BPF | 🔴 |
| [15-lsm-linux-security-modules](15-lsm-linux-security-modules/) | AppArmor, SELinux, Landlock | 🔴 |
| [16-unshare-and-nsenter](16-unshare-and-nsenter/) | Hands-on namespace tools | 🟡 |
| [17-building-a-container-from-scratch](17-building-a-container-from-scratch/) | chroot + namespaces + cgroups | 🔴 |
| [18-proc-filesystem](18-proc-filesystem/) | /proc inspection | 🟡 |
