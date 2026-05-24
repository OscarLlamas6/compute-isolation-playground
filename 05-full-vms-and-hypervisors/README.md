# 05 — Full VMs and Hypervisors 🟡🔴

Traditional full hardware virtualization — the most complete isolation available. Each VM gets its own kernel, so a bug in a guest kernel cannot affect the host or other guests.

**Category prerequisites:** 01-linux-primitives/00-fundamentals (KVM uses kernel namespaces too)
**Core kernel features:** KVM module (`kvm.ko`, `kvm-intel.ko`/`kvm-amd.ko`), IOMMU, vfio

## Subfolders

| # | Topic | Level |
|---|-------|-------|
| [00-fundamentals](00-fundamentals/) | Type-1 vs Type-2, VMX/SVM, IOMMU | 🟡 |
| [01-kvm](01-kvm/) | Linux Kernel-based Virtual Machine | 🟡 |
| [02-qemu](02-qemu/) | Full system emulator + KVM accelerator | 🟡 |
| [03-libvirt](03-libvirt/) | Management API for KVM/QEMU | 🟡 |
| [04-virsh](04-virsh/) | libvirt CLI | 🟡 |
| [05-virt-manager](05-virt-manager/) | libvirt GUI | 🟢 |
| [06-virt-install](06-virt-install/) | CLI VM provisioning | 🟡 |
| [07-xen](07-xen/) | Type-1 hypervisor, used in AWS EC2 historically | 🔴 |
| [08-hyper-v](08-hyper-v/) | Microsoft's hypervisor, WSL2 underneath | 🟡 |
| [09-virtualbox](09-virtualbox/) | Type-2, cross-platform, good for labs | 🟢 |
| [10-vmware-workstation-esxi](10-vmware-workstation-esxi/) | Commercial, enterprise context | 🟡 |
| [11-cloud-init](11-cloud-init/) | VM bootstrapping in cloud environments | 🟡 |
| [12-vtpm-and-secure-boot](12-vtpm-and-secure-boot/) | Virtual TPM, measured boot | 🔴 |
| [13-pci-passthrough-vfio](13-pci-passthrough-vfio/) | GPU and device passthrough | 🔴 |
| [14-vm-live-migration](14-vm-live-migration/) | Moving running VMs between hosts | 🔴 |
| [15-vm-vs-microvm-vs-container](15-vm-vs-microvm-vs-container/) | Full isolation comparison | 🟡 |
