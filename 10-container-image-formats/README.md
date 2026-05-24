# 10 — Container Image Formats 🟡🔴

How container images are built, layered, stored, signed, and distributed. Covers the OCI specifications and the entire toolchain from Dockerfile-based builds to daemon-free and Nix-based approaches.

**Category prerequisites:** 02-container-runtimes/01-docker (familiarity with image concepts), 12-storage-and-filesystems/01-overlayfs
**Core kernel features:** overlayfs (for layered image storage), namespaces (for build isolation)

## Subfolders

| # | Topic | Level |
|---|-------|-------|
| [00-fundamentals](00-fundamentals/) | OCI image spec, layers, manifests, CAS | 🟡 |
| [01-oci-image-spec](01-oci-image-spec/) | The standard: manifest, config, layers | 🟡 |
| [02-oci-distribution-spec](02-oci-distribution-spec/) | The registry API standard | 🟡 |
| [03-docker-image-format](03-docker-image-format/) | History and compatibility with OCI | 🟡 |
| [04-buildah](04-buildah/) | Building OCI images script-by-script | 🟡 |
| [05-kaniko](05-kaniko/) | Building images inside Kubernetes | 🟡 |
| [06-buildkit](06-buildkit/) | Docker's modern build engine | 🟡 |
| [07-buildpacks-cncf](07-buildpacks-cncf/) | Paketo — no Dockerfile needed | 🟡 |
| [08-nix-oci-images](08-nix-oci-images/) | Deterministic images with dockerTools | 🔴 |
| [09-apko](09-apko/) | Alpine-based minimal image builder | 🔴 |
| [10-wolfi-os](10-wolfi-os/) | Undistro for containers, Chainguard | 🔴 |
| [11-image-signing-cosign](11-image-signing-cosign/) | Sigstore/Cosign image signing | 🔴 |
| [12-sbom-generation](12-sbom-generation/) | Syft, Trivy for Software Bill of Materials | 🔴 |
| [13-image-scanning](13-image-scanning/) | Trivy, Grype — vulnerability scanning | 🟡 |
| [14-layer-optimization](14-layer-optimization/) | Minimizing layers, scratch, distroless | 🟡 |
| [15-multi-arch-images](15-multi-arch-images/) | buildx, QEMU emulation, cross-compilation | 🔴 |
