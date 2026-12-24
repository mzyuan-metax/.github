
# Mars HTHPCC Adaptation <sub><em>by mzyuan</em></sub>

> Open-source porting, adaptation, and performance optimization of AI frameworks,
> operator libraries, and developer toolchains for the Mars HTHPCC platform on Mars GPU.

## 1. Overview

This organization hosts community porting and optimization work that brings upstream
open-source AI frameworks, operator libraries, and developer toolchains to the Mars
HTHPCC platform on Mars GPU. Each repository keeps `main` aligned with the upstream
`main` branch plus platform adaptation, while upstream tag branches maintain
version-specific ports, fixes, and performance improvements.

- **End-to-end workflow**: adaptation → functional testing → performance benchmarking →
  Mars-specific optimization → runnable demos → release.
- **Engineering assets**: skills, development conventions, testing standards, and a
  controlled self-evolution loop are maintained in
  [mars-hpcc-agents](https://github.com/mzyuan-metax/mars-hpcc-agents).
- **Autonomous development**: adaptation, iterative optimization, and publishing are
  driven autonomously by DSH Agents under these conventions. All releases are
  **community builds, not official upstream or vendor releases**.
- **Dual publishing**: releases are mirrored on
  [GitHub](https://github.com/mzyuan-metax) and [Gitee](https://gitee.com/mzyuan-metax),
  with release artifacts and progress tracked in the organization's Projects.

## 2. Agents

- **Skills & specifications**: [mars-hpcc-agents](https://github.com/mzyuan-metax/mars-hpcc-agents)
  holds all maintenance skills, lifecycle rules, and `mars/` project-layout conventions.
- **Setup**: copy `skills/mars-hpcc-*` from `mars-hpcc-agents` into `~/.dsh/skills/`
  and start a new agent session.
- **Quality gate**: the `mars-hpcc-audit` skill enforces red-line checks, naming hygiene,
  and false-positive classification through deterministic scripts (`audit.sh`).

## 3. Repositories

Repositories with recent adaptation commits. The **Version** column shows the latest
adapted upstream version; the full list of supported versions is shown on a separate
line in each **Introduction**.

### 3.1 Inference Serving

Online serving for LLM, VLM, and Omni workloads.

| Framework | Version | Introduction |
|---|---|---|
| [vllm-omni-mars](https://github.com/mzyuan-metax/vllm-omni-mars) | 0.35.0 | Multimodal / omni serving extension for vLLM<br>Supported versions: 0.35.0, 0.34.0, 0.32.0, 0.30.0 |

### 3.2 Model Toolchains & Runtimes

Model runtimes and toolchains for inference, translation, diffusion, and speech.

| Framework | Version | Introduction |
|---|---|---|
| [autodock-gpu-mars](https://github.com/mzyuan-metax/autodock-gpu-mars) | -main | AutoDock-GPU on Mars HTHPCC Platform |
| [deep-gemm-mars](https://github.com/mzyuan-metax/deep-gemm-mars) | 0.5.1 | DeepGEMM on Mars HTHPCC Platform<br>Supported versions: 0.5.1, 0.5.0 |
| [whisperx-mars](https://github.com/mzyuan-metax/whisperx-mars) | 3.8.6 | Speech recognition with word-level timestamps and alignment |
| [mooncake-mars](https://github.com/mzyuan-metax/mooncake-mars) | 0.3.12 | Mooncake on Mars HTHPCC Platform |
| [ctranslate2-mars](https://github.com/mzyuan-metax/ctranslate2-mars) | 4.9.4 | Optimized inference engine for Transformer models |
| [transformer-engine-mars](https://github.com/mzyuan-metax/transformer-engine-mars) | 2.22 | Transformer Engine Python API compatibility layer |
| [flash-prefill-mars](https://github.com/mzyuan-metax/flash-prefill-mars) | 1.0.0 | Block-sparse prefill attention via hcTriton |

### 3.3 Training

Training frameworks and distributed training stacks.

| Framework | Version | Introduction |
|---|---|---|
| *No repositories yet* | — | Reserved for upcoming ports |

### 3.4 Frameworks

General-purpose deep learning frameworks.

| Framework | Version | Introduction |
|---|---|---|
| [pytorch-mars](https://github.com/mzyuan-metax/pytorch-mars) | 2.15.0 | Core PyTorch framework port<br>Supported versions: 2.15.0, 2.13.1, 2.13.0, 2.10.0, 2.8.0, 2.6.0, 2.4.0, 2.0.0 |

### 3.5 Attention & Sequence Models

Attention kernels, linear and sparse attention, and sequence models.

| Framework | Version | Introduction |
|---|---|---|
| [flash-attn-4-mars](https://github.com/mzyuan-metax/flash-attn-4-mars) | 0.2.0 | Standalone FlashAttention-4 kernel implementation with built-in codegen<br>Supported versions: 0.2.0, 0.1.0 |
| [flash-attn-3-mars](https://github.com/mzyuan-metax/flash-attn-3-mars) | 3.1.0 | FlashAttention-3 public API compatibility layer<br>Supported versions: 3.1.0, 3.0.0 |
| [flash-attention-mars](https://github.com/mzyuan-metax/flash-attention-mars) | 2.6.3 | Fast exact attention with 4 independently packaged sub-libraries |
| [flash-linear-attention-mars](https://github.com/mzyuan-metax/flash-linear-attention-mars) | 0.5.0 | Linear attention (FLA) Python + Triton kernels |
| [qwen-sparse-attn-mars](https://github.com/mzyuan-metax/qwen-sparse-attn-mars) | 1.0.1 | Sparse paged GQA attention with split-K selection |
| [hstu-attn-mars](https://github.com/mzyuan-metax/hstu-attn-mars) | 1.0 | Hierarchical sequential transduction attention for generative recommendation |
| [mamba-ssm-mars](https://github.com/mzyuan-metax/mamba-ssm-mars) | 2.2.4 | Selective scan state-space model kernels |
| [flash-kda-mars](https://github.com/mzyuan-metax/flash-kda-mars) | 0.0.1 | KDA fused recurrent attention operator |
| [causal-conv1d-mars](https://github.com/mzyuan-metax/causal-conv1d-mars) | 1.7.0 | Causal depthwise 1D convolution (CUDA extension via cu-bridge) |

### 3.6 Quantization, Kernels & Operator Libraries

Quantization, fast transforms, and GPU operator libraries.

| Framework | Version | Introduction |
|---|---|---|
| [bitsandbytes-mars](https://github.com/mzyuan-metax/bitsandbytes-mars) | 0.45.2 | k-bit quantization, LLM.int8, NF4 / FP4 data types |
| [fast-hadamard-transform-mars](https://github.com/mzyuan-metax/fast-hadamard-transform-mars) | 1.1.0 | Fast Hadamard transform CUDA extension |

### 3.7 Compilers, Runtimes & Memory

Compiler backends, kernel DSLs, memory management, and KV cache.

| Framework | Version | Introduction |
|---|---|---|
| [lmcache-mars](https://github.com/mzyuan-metax/lmcache-mars) | 0.5.4 | LLM inference KV cache management layer |
| [tvm-ffi-mars](https://github.com/mzyuan-metax/tvm-ffi-mars) | 0.1.11 | TVM FFI with first-class hpcc device type |
| [tilelang-mars](https://github.com/mzyuan-metax/tilelang-mars) | 0.1.13 | TileLang DSL with hpcc codegen backend (TIR → htcc) |
| [tileops-mars](https://github.com/mzyuan-metax/tileops-mars) | 0.1.0 | Spec-driven LLM operator library on tilelang.hpcc |
| [pynvml-mars](https://github.com/mzyuan-metax/pynvml-mars) | 13.620.70 | Clean-room Python binding for GPU management |

### 3.8 Benchmarks

Sample suites and benchmark cases for validation.

| Framework | Version | Introduction |
|---|---|---|
| *No repositories yet* | — | Reserved for upcoming ports |

### 3.9 Scientific Computing

GPU-accelerated scientific computing and data analytics.

| Framework | Version | Introduction |
|---|---|---|
| [cugraph-mars](https://github.com/mzyuan-metax/cugraph-mars) | 26.12.00 | GPU-accelerated graph analytics |
| [cuml-mars](https://github.com/mzyuan-metax/cuml-mars) | 26.12.00 | GPU-accelerated machine learning |
| [raft-mars](https://github.com/mzyuan-metax/raft-mars) | 26.12.00 | RAPIDS core primitives and utilities |

### 3.10 AI4S

AI for Science, graph learning, and genomics.

| Framework | Version | Introduction |
|---|---|---|
| [ngia-mars](https://github.com/mzyuan-metax/ngia-mars) | -main | GPU-accelerated genomic indexing and alignment |
| [gasal2-mars](https://github.com/mzyuan-metax/gasal2-mars) | -main | GPU-accelerated biological sequence alignment |
| [pyg-mars](https://github.com/mzyuan-metax/pyg-mars) | 2.8.1 | PyTorch Geometric graph machine learning library |
## 4. Maintenance

- **Specifications**: repository lifecycle, README layout, `mars/` structure, testing
  coverage, and release conventions are defined in `mars-hpcc-github`.
- **Audit**: `mars-hpcc-audit` governs red-line checks, false-positive classification,
  audit ledger, and feedback into skills.
- **Self-evolution**: project iterations feed back into project skills, Mars platform
  skills, and specification skills through a controlled RSI loop.

## 5. Support

<table><tr>
<td align="center"><img src="images/donate.png" alt="Donate" width="140" /><br/>Donate</td>
<td></td>
<td align="center"><img src="images/wechat.png" alt="WeChat" width="140" /><br/>WeChat</td>
</tr></table>

## Disclaimer

The code in this organization is adapted from upstream open-source projects for research
and testing only. Users shall bear all risks including system exceptions, GPU hardware
damage, data loss, etc. The maintainers are not liable for any damages. By using this
code, you agree to this disclaimer. Contact: labelnet@foxmail.com.
