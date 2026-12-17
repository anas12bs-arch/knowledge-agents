---
title: "pytorch/pytorch v2.16.0 released"
url: "https://github.com/pytorch/pytorch/releases/tag/v2.16.0"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "pytorch"]
date: "2026-12-17T18:26:54Z"
metadata:
  repo: "pytorch/pytorch"
  version: "v2.16.0"
---

# pytorch/pytorch v2.16.0 released

> Source: github-releases | Category: changelog | 2026-12-17T18:26:54Z

## pytorch/pytorch — v2.16.0

# PyTorch 2.16.0 Release Notes

- [Highlights](#highlights)
- [Backwards Incompatible Changes](#backwards-incompatible-changes)
- [Deprecations](#deprecations)
- [New Features](#new-features)
- [Improvements](#improvements)
- [Bug fixes](#bug-fixes)
- [Performance](#performance)
- [Security](#security)
- [Developers](#developers)

# Highlights

- **Deprecated TorchScript frontend APIs are removed:** `torch.jit.script`, `trace`, `load`, `save`, `freeze` and related APIs, and `torch.load` of TorchScript archives, now raise errors; migrate to `torch.export`, `torch.compile` or ExecuTorch, as appropriate (#203621)
- **`torch.compiler.precompile` captures whole programs:** `DynamoTracer` is the default, so a capture can span graph breaks, shape-dependent branches and multiple calls, and serving can run with no compilation at all (#198138, #198217, #198953)
- **C++ FakeTensor (opt-in)** speeds up the FakeTensor work behind `torch.compile` and `torch.export` by about 22x per operator and reduces compile time by up to 30%; set `torch._dynamo.config.use_cpp_fake_tensor = True` or `CPP_FAKETENSOR=1`, with no code changes (#203092, #203853, #204979, #205160)
- **Public functional collectives** in `torch.distributed.functional_collectives`, with autograd support and per-collective NCCL configuration; `torch.distributed.nn.functional` is deprecated (#200479, #194826, #200480)
- **Encrypted distributed traffic:** TCPStore rendezvous can use TLS with certificates or TLS 1.3 pre-shared keys, and NCCL TCP sockets can be encrypted with a pre-shared key (#204159, #204294, #204291)
- **Process group backends written in Python** through the new public `dist.BackendBase`, and one-sided transports gain a Mooncake backend and multi-peer endpoints (#200689, #202780, #202536)
- **CUDA graphs for AOTInductor models**, checked at compile time and run through `run_with_lazy_cuda_graphs`, plus AOTInductor, CUDA graph tree and FlexAttention support for out-of-tree accelerators (#202229, #202231, #204396, #194598)
- **Faster Apple Silicon** as attention, LSTM, FFT and normalization move to native Metal kernels (#201745, #201411)
- **Broader platform support:** CUDA 13.5 wheels alongside the default CUDA 13.2, ROCm 10.1 and 10.2 wheels, Windows CUDA wheels that use NVIDIA's PyPI runtime packages, and faster FSDP2 sharding on non-zero dimensions (#204391, #196753, #194056, #197204)

For more details about these highlighted features, you can look at the release blogpost. Below are the full release notes for this release. Backwards incompatible changes, deprecations and new features link up to three of their pull requests; every pull request in the release is listed by area in the [release notes worksheets](https://github.com/meta-pytorch/torch-release-notes/tree/main/2.16.0).

# Backwards Incompatible Changes

## JIT

### Remove the deprecated `torch.jit` frontend APIs `script`, `script_method`, `interface`, `trace`, `trace_module`, `load`, `save`, `freeze`, `optimize_for_inference`, `set_fusion_strategy`, `fork` and `wait`, and TorchScript loading in `torch.load` (#203621)

Calling them raises `AttributeError: module 'torch.jit' has no attribute '<name>'`. `torch.load` raises the `RuntimeError` below for every TorchScript archive, including those from C++ `torch::save`; tensor and `state_dict` checkpoints still load. `ScriptModule`, `CompilationUnit`, `ignore`, `unused`, `is_scripting`, `is_tracing` and C++ `torch::jit::load` remain. Move each use to its replacement, as appropriate: `torch.compile` to speed up a model in Python, `torch.export` to capture a model and save it for deployment, and ExecuTorch for mobile and edge devices. Pass C++ tensors to Python with `torch::pickle_save`, or load old archives with PyTorch 2.15.

Version 2.15:
```python
>>> torch.jit.save(torch.jit.script(MyModule()), "m.pt")  # FutureWarning
>>> torch.load("m.pt", weights_only=False)
RecursiveScriptModule(original_name=MyModule)
```

Versi
