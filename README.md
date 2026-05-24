# compute-isolation-playground

A hands-on exploration of every workload isolation and virtualization technology — from raw Linux kernel primitives (namespaces, cgroups, capabilities) up through containers, system containers, microVMs, full VMs, unikernels, WASM runtimes, and eBPF. ~180 topics across 15 categories. The folder numbering IS the learning path.

---

## The isolation spectrum

| Technology          | Isolation unit  | Kernel shared? | Startup   | Overhead  | Use case                        |
|---------------------|-----------------|----------------|-----------|-----------|--------------------------------|
| Process (baseline)  | Process         | Yes            | ~1ms      | None      | Single-host apps                |
| Namespaces only     | Process group   | Yes            | ~5ms      | Minimal   | Learning, custom runtimes       |
| Container (Docker)  | Container       | Yes            | ~50ms     | Low       | App packaging and deployment    |
| System container    | OS instance     | Yes            | ~500ms    | Low       | Full OS without VM overhead     |
| MicroVM             | MicroVM         | No             | ~125ms    | Low-Med   | Serverless, secure multi-tenant |
| Full VM             | VM              | No             | ~5s       | Medium    | Full isolation, legacy apps     |
| Unikernel           | Library OS      | No             | ~1ms      | Very low  | Single-purpose, ultra-secure    |
| WASM runtime        | Module          | Yes (WASI)     | ~1ms      | Very low  | Edge, portable, sandboxed       |
| gVisor              | Container+      | Partial        | ~200ms    | Medium    | Untrusted workloads             |

---

## Level legend

- 🟢 Beginner | 🟡 Intermediate | 🔴 Advanced | 🔵 Expert

---

## Recommended learning path

```
Weeks 1-3:   01                          (Linux primitives — the foundation of everything else)
Weeks 4-6:   02 → 10                    (container runtimes + image formats — solidify your Docker knowledge)
Weeks 7-9:   03 → 11 → 12              (system containers + networking + storage)
Weeks 10-12: 07 → 13                    (sandboxing + security and escape techniques)
Weeks 13-15: 04 → 05                    (microVMs + full VMs / hypervisors)
Weeks 16-18: 06 → 08                    (unikernels + WASM runtimes)
Weeks 19-22: 09                          (eBPF — how modern tools work under the hood)
Weeks 23-24: 14 → 15                    (benchmarks + emerging technologies)

Note: Category 01 (Linux primitives) is a prerequisite for everything.
      Don't skip it even if you already know Docker well.
```

---

## Categories

| # | Category | Level | Summary |
|---|----------|-------|---------|
| [01](01-linux-primitives/) | Linux Primitives | 🟢🟡🔴 | The foundation of ALL isolation technologies. namespaces, cgroups, capabilities, seccomp. |
| [02](02-container-runtimes/) | Container Runtimes | 🟢🟡🔴 | OS-level isolation using Linux primitives. Docker, Podman, containerd, runc and friends. |
| [03](03-system-containers/) | System Containers | 🟡🔴 | Full-OS containers with an init system. LXC, LXD, Incus, systemd-nspawn. |
| [04](04-microvms/) | MicroVMs | 🟡🔴 | Lightweight KVM-based VMs with ms startup. Firecracker, Cloud Hypervisor, Kata Containers. |
| [05](05-full-vms-and-hypervisors/) | Full VMs & Hypervisors | 🟡🔴 | Complete hardware virtualization. KVM, QEMU, libvirt, Xen, VirtualBox. |
| [06](06-unikernels/) | Unikernels | 🔴🔵 | App + minimal OS compiled into one binary. MirageOS, Unikraft, OSv, Nanos. |
| [07](07-sandboxing/) | Sandboxing | 🟡🔴 | Process-level isolation without a VM. gVisor, Bubblewrap, Firejail, Landlock. |
| [08](08-wasm-runtimes/) | WASM Runtimes | 🟡🔴🔵 | WebAssembly outside the browser. Wasmtime, WasmEdge, Spin, WASI. |
| [09](09-ebpf/) | eBPF | 🔴🔵 | Programmable kernel extension. The foundation of Cilium, Falco, Tetragon. |
| [10](10-container-image-formats/) | Container Image Formats | 🟡🔴 | OCI spec, image layers, signing, scanning, multi-arch, Nix/Chainguard images. |
| [11](11-workload-networking/) | Workload Networking | 🟡🔴 | veth pairs → bridges → overlays → CNI → eBPF forwarding. |
| [12](12-storage-and-filesystems/) | Storage & Filesystems | 🟡🔴 | overlayfs, bind mounts, CSI, virtiofs, 9P, storage backends. |
| [13](13-security-and-escape/) | Security & Escape | 🔴🔵 | Security models, escape techniques (educational), hardening per technology. |
| [14](14-benchmarks-and-comparisons/) | Benchmarks & Comparisons | 🟡🔴 | Data-driven tradeoffs: startup time, memory, CPU, network, storage, density. |
| [15](15-emerging-and-new/) | Emerging & New | 🔵 | Confidential computing, TEEs, WASM+K8s, hermetic builds. Living category. |

---

## Comparison table

| Topic | Category | Level | Kernel shared? | Startup time | Key tool/command | Status |
|-------|----------|-------|----------------|--------------|------------------|--------|
| | | | | | | |

---

## Progress

### 01 - Linux Primitives 🟢🟡🔴
- [ ] 🟢 00-fundamentals
- [ ] 🟢 01-linux-namespaces-overview
- [ ] 🟡 02-mnt-namespace
- [ ] 🟡 03-pid-namespace
- [ ] 🟡 04-net-namespace
- [ ] 🟡 05-ipc-namespace
- [ ] 🟡 06-uts-namespace
- [ ] 🟡 07-user-namespace
- [ ] 🟡 08-cgroup-namespace
- [ ] 🔴 09-time-namespace
- [ ] 🟡 10-cgroups-v1
- [ ] 🟡 11-cgroups-v2
- [ ] 🟡 12-linux-capabilities
- [ ] 🟡 13-seccomp
- [ ] 🔴 14-seccomp-bpf
- [ ] 🔴 15-lsm-linux-security-modules
- [ ] 🟡 16-unshare-and-nsenter
- [ ] 🔴 17-building-a-container-from-scratch
- [ ] 🟡 18-proc-filesystem

### 02 - Container Runtimes 🟢🟡🔴
- [ ] 🟢 00-fundamentals
- [ ] 🟢 01-docker
- [ ] 🟡 02-docker-advanced
- [ ] 🟡 03-podman
- [ ] 🟡 04-podman-advanced
- [ ] 🟡 05-containerd
- [ ] 🟡 06-cri-o
- [ ] 🟡 07-nerdctl
- [ ] 🟡 08-buildah
- [ ] 🟡 09-skopeo
- [ ] 🔴 10-runc
- [ ] 🔴 11-crun
- [ ] 🔴 12-youki
- [ ] 🔴 13-rootless-containers
- [ ] 🟡 14-runtime-comparison

### 03 - System Containers 🟡🔴
- [ ] 🟡 00-fundamentals
- [ ] 🟡 01-lxc
- [ ] 🟡 02-lxd
- [ ] 🟡 03-incus
- [ ] 🟡 04-systemd-nspawn
- [ ] 🟡 05-machinectl
- [ ] 🔴 06-openvz
- [ ] 🔴 07-system-container-networking
- [ ] 🟡 08-system-containers-vs-vms

### 04 - MicroVMs 🟡🔴
- [ ] 🟡 00-fundamentals
- [ ] 🟡 01-firecracker
- [ ] 🔴 02-firecracker-jailer
- [ ] 🔴 03-cloud-hypervisor
- [ ] 🔴 04-qemu-microvm
- [ ] 🟡 05-kata-containers
- [ ] 🔴 06-kata-with-firecracker
- [ ] 🔴 07-kata-with-cloud-hypervisor
- [ ] 🔴 08-lkvm-kvmtool
- [ ] 🔴 09-microvm-nix
- [ ] 🔴 10-flintlock
- [ ] 🔴 11-microvm-networking
- [ ] 🟡 12-microvm-benchmarks

### 05 - Full VMs & Hypervisors 🟡🔴
- [ ] 🟡 00-fundamentals
- [ ] 🟡 01-kvm
- [ ] 🟡 02-qemu
- [ ] 🟡 03-libvirt
- [ ] 🟡 04-virsh
- [ ] 🟢 05-virt-manager
- [ ] 🟡 06-virt-install
- [ ] 🔴 07-xen
- [ ] 🟡 08-hyper-v
- [ ] 🟢 09-virtualbox
- [ ] 🟡 10-vmware-workstation-esxi
- [ ] 🟡 11-cloud-init
- [ ] 🔴 12-vtpm-and-secure-boot
- [ ] 🔴 13-pci-passthrough-vfio
- [ ] 🔴 14-vm-live-migration
- [ ] 🟡 15-vm-vs-microvm-vs-container

### 06 - Unikernels 🔴🔵
- [ ] 🔴 00-fundamentals
- [ ] 🔴 01-mirageos
- [ ] 🔴 02-unikraft
- [ ] 🔴 03-osv
- [ ] 🔴 04-nanos
- [ ] 🔴 05-ops-tool
- [ ] 🔴 06-includeos
- [ ] 🔵 07-unikernel-networking
- [ ] 🔵 08-solo5
- [ ] 🔴 09-unikernels-vs-containers
- [ ] 🔴 10-unikernels-in-production

### 07 - Sandboxing 🟡🔴
- [ ] 🟡 00-fundamentals
- [ ] 🟡 01-gvisor
- [ ] 🔴 02-gvisor-runsc
- [ ] 🔴 03-gvisor-platforms
- [ ] 🟡 04-bubblewrap
- [ ] 🟡 05-firejail
- [ ] 🔴 06-landlock-lsm
- [ ] 🔴 07-pledge-and-unveil
- [ ] 🟡 08-sandbox-comparison
- [ ] 🔴 09-browser-sandboxing

### 08 - WASM Runtimes 🟡🔴🔵
- [ ] 🟡 00-fundamentals
- [ ] 🟡 01-wasmtime
- [ ] 🟡 02-wasmedge
- [ ] 🟡 03-wasmer
- [ ] 🟡 04-wamr
- [ ] 🟡 05-spin
- [ ] 🔴 06-spinkube
- [ ] 🔴 07-wasmcloud
- [ ] 🔴 08-wasm-component-model
- [ ] 🔴 09-wasi-preview2
- [ ] 🟡 10-wasm-vs-containers
- [ ] 🔴 11-wasm-in-kubernetes
- [ ] 🔵 12-wasm-on-the-edge

### 09 - eBPF 🔴🔵
- [ ] 🔴 00-fundamentals
- [ ] 🔴 01-bpf-program-types
- [ ] 🔴 02-bpf-maps
- [ ] 🔴 03-bpf-helpers
- [ ] 🔴 04-libbpf
- [ ] 🔴 05-bpftrace
- [ ] 🔴 06-bcc-tools
- [ ] 🔴 07-bpftool
- [ ] 🔵 08-xdp-express-data-path
- [ ] 🔴 09-tc-hooks
- [ ] 🔴 10-cgroup-bpf
- [ ] 🔵 11-lsm-bpf
- [ ] 🔵 12-cilium-internals
- [ ] 🔵 13-falco-internals
- [ ] 🔵 14-tetragon
- [ ] 🔵 15-pixie
- [ ] 🔵 16-ebpf-for-container-networking

### 10 - Container Image Formats 🟡🔴
- [ ] 🟡 00-fundamentals
- [ ] 🟡 01-oci-image-spec
- [ ] 🟡 02-oci-distribution-spec
- [ ] 🟡 03-docker-image-format
- [ ] 🟡 04-buildah
- [ ] 🟡 05-kaniko
- [ ] 🟡 06-buildkit
- [ ] 🟡 07-buildpacks-cncf
- [ ] 🔴 08-nix-oci-images
- [ ] 🔴 09-apko
- [ ] 🔴 10-wolfi-os
- [ ] 🔴 11-image-signing-cosign
- [ ] 🔴 12-sbom-generation
- [ ] 🟡 13-image-scanning
- [ ] 🟡 14-layer-optimization
- [ ] 🔴 15-multi-arch-images

### 11 - Workload Networking 🟡🔴
- [ ] 🟡 00-fundamentals
- [ ] 🟡 01-veth-pairs
- [ ] 🟡 02-linux-bridge
- [ ] 🔴 03-macvlan-and-ipvlan
- [ ] 🔴 04-overlay-networks-vxlan
- [ ] 🟡 05-cni-spec
- [ ] 🟡 06-cni-plugins
- [ ] 🟡 07-container-dns
- [ ] 🟡 08-iptables-and-containers
- [ ] 🔴 09-nftables-replacing-iptables
- [ ] 🔴 10-ebpf-networking
- [ ] 🔴 11-wireguard-for-workloads
- [ ] 🔴 12-service-mesh-sidecar-model
- [ ] 🔴 13-network-policy-enforcement

### 12 - Storage & Filesystems 🟡🔴
- [ ] 🟡 00-fundamentals
- [ ] 🟡 01-overlayfs
- [ ] 🔴 02-overlayfs-internals
- [ ] 🟡 03-bind-mounts
- [ ] 🟡 04-tmpfs
- [ ] 🟡 05-devtmpfs
- [ ] 🟡 06-volume-drivers
- [ ] 🔴 07-csi-spec
- [ ] 🔴 08-fuse-filesystems
- [ ] 🔴 09-virtiofs
- [ ] 🔴 10-9p-filesystem
- [ ] 🔴 11-storage-backends
- [ ] 🟡 12-ephemeral-vs-persistent-storage

### 13 - Security & Escape 🔴🔵
- [ ] 🔴 00-fundamentals
- [ ] 🔴 01-container-attack-surface
- [ ] 🔴 02-capabilities-hardening
- [ ] 🔴 03-seccomp-profiles
- [ ] 🔴 04-apparmor-profiles
- [ ] 🔴 05-selinux-for-containers
- [ ] 🔴 06-rootless-deep-dive
- [ ] 🔴 07-privileged-containers
- [ ] 🔵 08-container-escape-techniques
- [ ] 🔵 09-vm-escape-concepts
- [ ] 🔴 10-gvisor-security-model
- [ ] 🔴 11-kata-security-model
- [ ] 🔴 12-wasm-security-model
- [ ] 🔴 13-supply-chain-attacks
- [ ] 🔴 14-runtime-security-tools
- [ ] 🔴 15-hardening-checklist

### 14 - Benchmarks & Comparisons 🟡🔴
- [ ] 🟡 00-fundamentals
- [ ] 🟡 01-startup-time-comparison
- [ ] 🟡 02-memory-overhead-comparison
- [ ] 🔴 03-cpu-overhead-comparison
- [ ] 🔴 04-network-throughput-comparison
- [ ] 🔴 05-storage-io-comparison
- [ ] 🟡 06-density-comparison
- [ ] 🟡 07-security-posture-matrix
- [ ] 🔴 08-oci-runtime-benchmark
- [ ] 🟡 09-choosing-the-right-isolation
- [ ] 🔴 10-real-world-architectures

### 15 - Emerging & New 🔵
- [ ] 🔵 00-fundamentals
- [ ] 🔵 01-confidential-computing
- [ ] 🔵 02-tee-trusted-execution-envs
- [ ] 🔵 03-nitro-enclaves-aws
- [ ] 🔵 04-wasm-plus-kubernetes
- [ ] 🔵 05-hermetic-builds-bazel-nix
- [ ] 🔵 06-process-vms
- [ ] 🔵 07-deno-and-v8-isolates
- [ ] 🔵 08-microvm-serverless
- [ ] 🔵 09-cgroup-v2-full-adoption
- [ ] 🔵 10-placeholder-new-topic

---

## Recommended resources

- [Linux Kernel Namespaces docs](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [cgroups v2 kernel docs](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html)
- [OCI Runtime Spec](https://github.com/opencontainers/runtime-spec)
- [OCI Image Spec](https://github.com/opencontainers/image-spec)
- [Firecracker design docs](https://github.com/firecracker-microvm/firecracker/tree/main/docs)
- [eBPF.io](https://ebpf.io/) — official eBPF learning hub
- [Unikraft docs](https://unikraft.org/docs/)
- [WASI spec](https://wasi.dev/)
- [Liz Rice — Container Security (O'Reilly)](https://www.oreilly.com/library/view/container-security/9781492056690/)
- [Ivan Velichko — container.training](https://container.training/)
- [Julia Evans — how containers work (zine)](https://wizardzines.com/zines/containers/)

---

## 15 - Emerging & New — special note

> This is a living category. As new isolation primitives, runtimes, or security techniques emerge, they will be added here. Particularly worth watching in 2026: WebAssembly Component Model stabilization, Confidential Computing mainstream adoption (AMD SEV-SNP, Intel TDX), and cgroup v2 becoming the default everywhere.
