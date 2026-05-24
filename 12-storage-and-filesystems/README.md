# 12 — Storage and Filesystems 🟡🔴

How isolated workloads get their filesystems, persist data, and share storage. From the overlayfs that powers every container image up to virtiofs for VM-host file sharing.

**Category prerequisites:** 01-linux-primitives/02-mnt-namespace, 10-container-image-formats/01-oci-image-spec
**Core kernel features:** overlayfs, bind mounts, mount namespaces, FUSE, virtio-fs

## Subfolders

| # | Topic | Level |
|---|-------|-------|
| [00-fundamentals](00-fundamentals/) | mount namespaces, pivot_root, container FSes | 🟡 |
| [01-overlayfs](01-overlayfs/) | The union filesystem powering all containers | 🟡 |
| [02-overlayfs-internals](02-overlayfs-internals/) | lower/upper/work dirs, whiteouts, opaque dirs | 🔴 |
| [03-bind-mounts](03-bind-mounts/) | Sharing host paths into containers | 🟡 |
| [04-tmpfs](04-tmpfs/) | In-memory filesystems | 🟡 |
| [05-devtmpfs](05-devtmpfs/) | /dev in containers | 🟡 |
| [06-volume-drivers](06-volume-drivers/) | Docker volume plugins, CSI spec | 🟡 |
| [07-csi-spec](07-csi-spec/) | Container Storage Interface standard | 🔴 |
| [08-fuse-filesystems](08-fuse-filesystems/) | User-space filesystems in containers | 🔴 |
| [09-virtiofs](09-virtiofs/) | Shared filesystem between host and VM | 🔴 |
| [10-9p-filesystem](10-9p-filesystem/) | Plan9 protocol, WSL2 | 🔴 |
| [11-storage-backends](11-storage-backends/) | devicemapper, overlay2, btrfs, zfs | 🔴 |
| [12-ephemeral-vs-persistent-storage](12-ephemeral-vs-persistent-storage/) | Stateless vs stateful patterns | 🟡 |
