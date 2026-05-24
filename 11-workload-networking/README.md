# 11 — Workload Networking 🟡🔴

How isolated workloads communicate — from a single veth pair all the way up to overlay networks and eBPF-based forwarding. Covers every layer of the container networking stack.

**Category prerequisites:** 01-linux-primitives/04-net-namespace, 02-container-runtimes/01-docker (for context)
**Core kernel features:** network namespaces, veth, Linux bridge, iptables/nftables, TC, XDP

## Subfolders

| # | Topic | Level |
|---|-------|-------|
| [00-fundamentals](00-fundamentals/) | netns, veth pairs, Linux bridge, Docker networking | 🟡 |
| [01-veth-pairs](01-veth-pairs/) | The virtual ethernet building block | 🟡 |
| [02-linux-bridge](02-linux-bridge/) | Software L2 switch in the kernel | 🟡 |
| [03-macvlan-and-ipvlan](03-macvlan-and-ipvlan/) | Direct NIC attachment for containers | 🔴 |
| [04-overlay-networks-vxlan](04-overlay-networks-vxlan/) | L2 over L3 — Swarm/older CNIs | 🔴 |
| [05-cni-spec](05-cni-spec/) | Container Network Interface standard | 🟡 |
| [06-cni-plugins](06-cni-plugins/) | bridge, macvlan, ipvlan, ptp, host-device | 🟡 |
| [07-container-dns](07-container-dns/) | Embedded DNS, resolv.conf, ndots | 🟡 |
| [08-iptables-and-containers](08-iptables-and-containers/) | DOCKER chain, NAT masquerade | 🟡 |
| [09-nftables-replacing-iptables](09-nftables-replacing-iptables/) | Modern netfilter | 🔴 |
| [10-ebpf-networking](10-ebpf-networking/) | tc redirect, XDP — no iptables | 🔴 |
| [11-wireguard-for-workloads](11-wireguard-for-workloads/) | Overlay without overhead | 🔴 |
| [12-service-mesh-sidecar-model](12-service-mesh-sidecar-model/) | Envoy sidecar — how Istio/Linkerd work | 🔴 |
| [13-network-policy-enforcement](13-network-policy-enforcement/) | L3/L4 policy via CNI | 🔴 |
