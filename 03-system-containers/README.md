# 03 — System Containers 🟡🔴

Containers that run a full OS init system — the middle ground between app containers and VMs. Ideal when you need a full Linux environment without VM overhead.

**Category prerequisites:** 02-container-runtimes, 01-linux-primitives/10-cgroups-v1
**Core kernel features:** Linux namespaces (all 8), cgroups v2, devtmpfs, cgroupfs

## Subfolders

| # | Topic | Level |
|---|-------|-------|
| [00-fundamentals](00-fundamentals/) | System vs app containers, init systems, PID 1 | 🟡 |
| [01-lxc](01-lxc/) | Linux Containers, the original | 🟡 |
| [02-lxd](02-lxd/) | LXC with REST API, Canonical | 🟡 |
| [03-incus](03-incus/) | Community fork of LXD | 🟡 |
| [04-systemd-nspawn](04-systemd-nspawn/) | systemd's built-in container tool | 🟡 |
| [05-machinectl](05-machinectl/) | Manage nspawn and VM images | 🟡 |
| [06-openvz](06-openvz/) | Legacy but still used in hosting | 🔴 |
| [07-system-container-networking](07-system-container-networking/) | Bridges, macvlan, ipvlan | 🔴 |
| [08-system-containers-vs-vms](08-system-containers-vs-vms/) | When to use each | 🟡 |
