# 08 — WASM Runtimes 🟡🔴🔵

WebAssembly outside the browser — portable, sandboxed, near-native speed. Emerging as an alternative to containers for edge computing and serverless where startup time and binary size matter most.

**Category prerequisites:** 02-container-runtimes/00-fundamentals (for comparison), 07-sandboxing/00-fundamentals (security model is similar)
**Core kernel features:** No special kernel features — WASM is user-space. Sandboxing via WASI capability model.

## Subfolders

| # | Topic | Level |
|---|-------|-------|
| [00-fundamentals](00-fundamentals/) | WASM, WASI, component model, container alternative | 🟡 |
| [01-wasmtime](01-wasmtime/) | Bytecode Alliance's runtime, reference impl | 🟡 |
| [02-wasmedge](02-wasmedge/) | CNCF project, optimized for cloud and AI | 🟡 |
| [03-wasmer](03-wasmer/) | Universal WASM runtime | 🟡 |
| [04-wamr](04-wamr/) | WebAssembly Micro Runtime, IoT/embedded | 🟡 |
| [05-spin](05-spin/) | Fermyon's framework for WASM microservices | 🟡 |
| [06-spinkube](06-spinkube/) | Spin apps on Kubernetes | 🔴 |
| [07-wasmcloud](07-wasmcloud/) | Distributed WASM application platform | 🔴 |
| [08-wasm-component-model](08-wasm-component-model/) | The new composition standard | 🔴 |
| [09-wasi-preview2](09-wasi-preview2/) | WASI 0.2, stable as of 2024 | 🔴 |
| [10-wasm-vs-containers](10-wasm-vs-containers/) | Startup time, size, security, portability | 🟡 |
| [11-wasm-in-kubernetes](11-wasm-in-kubernetes/) | runwasi, containerd-wasm-shims | 🔴 |
| [12-wasm-on-the-edge](12-wasm-on-the-edge/) | Cloudflare Workers, Fastly Compute | 🔵 |
