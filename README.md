# Harsha Karimikonda

**ML Systems & Software Engineer**

I build model-serving systems and measure how scheduling, memory layout, and GPU communication affect inference performance. I’m pursuing an MS in Computer Science at the University of Florida. Previously, as an Associate Data Scientist at Gramener (Straive), I designed ML system architectures, automated deployment pipelines, and worked on scaling concurrent inference services.

**Available for Summer 2027 internships** in ML systems, software engineering, and infrastructure.

[Portfolio](https://harsha-karimikonda.github.io/) · [LinkedIn](https://www.linkedin.com/in/harsha-karimikonda-602a47214/) · [MLThings newsletter](https://mlthings.beehiiv.com/) · [Email](mailto:harshakarimikonda22@gmail.com)

## Featured projects

### [Rust LLM Serving Engine (RLSE)](https://github.com/Harsha-Karimikonda/mini-serve-rs)

Rust-native Qwen serving with Candle on CPU, Apple Metal, and NVIDIA CUDA. The engine supports continuous batching, prefix caching, and token streaming. CUDA builds offer opt-in physical KV-cache paging for decode. [A100 validation results](https://github.com/Harsha-Karimikonda/mini-serve-rs/blob/main/docs/colab_cuda_kernels/validation_workflow.md#modal-a100-correctness-run-2026-11-23)

### [GPU Collective Communication Fusion Analyzer](https://github.com/Harsha-Karimikonda/gpu_fusion_analyzer)

Benchmarked three NCCL AllReduce strategies across 65 configurations on two NVIDIA H100s. In the repeat run with eight 64 KiB tensors, median latency fell from **209.4 µs** for separate calls to **114.1 µs** with packed fusion and **37.4 µs** with preallocated contiguous storage. For 4–32 tensors, packing was faster through 8 MiB per tensor, and separate calls were faster at 16 MiB in both runs. [Raw measurements](https://github.com/Harsha-Karimikonda/gpu_fusion_analyzer/blob/main/results/benchmark-topology/raw.csv)

### [ONNX Image Prediction Server](https://github.com/Harsha-Karimikonda/onnx-server)

A FastAPI service for CPU image inference with ONNX Runtime, a bundled INT8 EfficientNet-Lite4 model, and a model registry with activation and rollback. In a local Apple silicon benchmark with eight concurrent clients, it measured **182–185 predictions/s** at **51–52 ms p95 latency**. [Benchmark setup and results](https://github.com/Harsha-Karimikonda/onnx-server#verify-and-measure)

## Open source

Contributed to Chonkie, a text-chunking library for retrieval pipelines. My merged changes added [Jina AI embeddings](https://github.com/feyninc/chonkie/pull/35) and fixed a [tokenizer serialization bug](https://github.com/feyninc/chonkie/pull/76). I also opened a [vLLM pull request](https://github.com/vllm-project/vllm/pull/56321) to optimize token assembly for n-gram speculative decoding.

## Distributed systems and infrastructure

- [Pastry in Erlang](https://github.com/Harsha-Karimikonda/dosp_project_3) — a team implementation of peer-to-peer routing that measures the average hop count for successful object lookups.
- [Erlang/OTP Reddit API](https://github.com/Harsha-Karimikonda/dosp_project_4.2) — a team project with a `gen_server` backend and independent CLI clients that communicate over HTTP.
- [HPC Job Scheduler](https://github.com/Harsha-Karimikonda/ads_project) — a discrete-event scheduler in Python with a custom AVL tree and indexed heap for job updates and cancellations.

I earned my BTech in Electronics and Communication Engineering from NIT Raipur and authored a Taylor & Francis book chapter on machine learning and VLSI.
