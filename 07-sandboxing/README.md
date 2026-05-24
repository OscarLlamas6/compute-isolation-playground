# 07 — Sandboxing 🟡🔴

Process-level isolation without a full VM or container. Lighter weight, different threat model — great for running untrusted code on the host OS without the overhead of a microVM.

**Category prerequisites:** 01-linux-primitives (seccomp, capabilities, LSM), 02-container-runtimes/00-fundamentals
**Core kernel features:** seccomp-bpf, Landlock LSM, user namespaces, ptrace

## Subfolders

| # | Topic | Level |
|---|-------|-------|
| [00-fundamentals](00-fundamentals/) | Threat models, syscall interception, capability dropping | 🟡 |
| [01-gvisor](01-gvisor/) | Google's user-space kernel | 🟡 |
| [02-gvisor-runsc](02-gvisor-runsc/) | gVisor as an OCI runtime | 🔴 |
| [03-gvisor-platforms](03-gvisor-platforms/) | ptrace vs KVM platform | 🔴 |
| [04-bubblewrap](04-bubblewrap/) | Flatpak's sandbox, used by GNOME apps | 🟡 |
| [05-firejail](05-firejail/) | Sandboxing for desktop Linux apps | 🟡 |
| [06-landlock-lsm](06-landlock-lsm/) | Stackable kernel-level sandboxing (Linux 5.13+) | 🔴 |
| [07-pledge-and-unveil](07-pledge-and-unveil/) | OpenBSD sandboxing, conceptual reference | 🔴 |
| [08-sandbox-comparison](08-sandbox-comparison/) | gVisor vs Bubblewrap vs Firejail vs Landlock | 🟡 |
| [09-browser-sandboxing](09-browser-sandboxing/) | Chrome/Firefox process isolation internals | 🔴 |
