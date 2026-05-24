# 02 — Container Runtimes 🟢🟡🔴

OS-level isolation using Linux namespaces and cgroups. The most common workload isolation layer in production today. Covers the full stack from high-level CLIs (Docker, Podman) down to the low-level OCI runtimes (runc, crun, youki).

**Category prerequisites:** 01-linux-primitives (especially 00-fundamentals and 01-linux-namespaces-overview)
**Core kernel features:** `clone(2)` with namespace flags, cgroups v1/v2, overlay filesystem

## Subfolders

| # | Topic | Level |
|---|-------|-------|
| [00-fundamentals](00-fundamentals/) | Runtime landscape, OCI spec, runc | 🟢 |
| [01-docker](01-docker/) | Engine, daemon, containerd underneath | 🟢 |
| [02-docker-advanced](02-docker-advanced/) | Multi-stage builds, buildx, compose v2 | 🟡 |
| [03-podman](03-podman/) | Daemonless, rootless, Docker drop-in | 🟡 |
| [04-podman-advanced](04-podman-advanced/) | Pods, quadlets, systemd integration | 🟡 |
| [05-containerd](05-containerd/) | Runtime powering Docker and Kubernetes | 🟡 |
| [06-cri-o](06-cri-o/) | Lightweight runtime for Kubernetes | 🟡 |
| [07-nerdctl](07-nerdctl/) | containerd CLI with Docker-compatible UX | 🟡 |
| [08-buildah](08-buildah/) | Build OCI images without a daemon | 🟡 |
| [09-skopeo](09-skopeo/) | Inspect and copy images without pulling | 🟡 |
| [10-runc](10-runc/) | Low-level OCI runtime by itself | 🔴 |
| [11-crun](11-crun/) | OCI runtime in C, faster than runc | 🔴 |
| [12-youki](12-youki/) | OCI runtime in Rust | 🔴 |
| [13-rootless-containers](13-rootless-containers/) | User namespaces, /etc/subuid deep dive | 🔴 |
| [14-runtime-comparison](14-runtime-comparison/) | docker vs podman vs containerd vs cri-o | 🟡 |
