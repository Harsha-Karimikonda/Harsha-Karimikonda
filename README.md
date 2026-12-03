# Harsha Karimikonda

I’m an MS student in Computer Science at the University of Florida and a former Associate Data Scientist at Gramener (Straive). I build model serving systems and study how scheduling, memory layout, and GPU communication affect performance.

[Portfolio](https://harsha-karimikonda.github.io/) · [LinkedIn](https://www.linkedin.com/in/harsha-karimikonda-602a47214/) · [MLThings newsletter](https://mlthings.beehiiv.com/) · [Email](mailto:harshakarimikonda22@gmail.com)

## Featured projects

### [Rust LLM Serving Engine](https://github.com/Harsha-Karimikonda/mini-serve-rs)

An LLM inference server built with Rust, Axum, and Candle. It serves Qwen models on CPU, Apple Metal, and NVIDIA CUDA, with iteration-level continuous batching, prefix caching, and token streaming. The repository includes Prometheus telemetry and [A100 validation results](https://github.com/Harsha-Karimikonda/mini-serve-rs/blob/main/docs/colab_cuda_kernels/validation_workflow.md#modal-a100-correctness-run-2026-11-23).

### [GPU Collective Communication Fusion Analyzer](https://github.com/Harsha-Karimikonda/gpu_fusion_analyzer)

Benchmarked three NCCL AllReduce strategies across 65 configurations on two NVIDIA H100s and repeated the sweep. With 4–32 tensors, packing beat separate calls through 8 MiB per tensor. At 16 MiB per tensor, separate calls were faster in both runs. [Raw measurements](https://github.com/Harsha-Karimikonda/gpu_fusion_analyzer/blob/main/results/benchmark-topology/raw.csv)

### [ONNX Image Prediction Server](https://github.com/Harsha-Karimikonda/onnx-server)

A CPU-first image classifier with a browser UI and a FastAPI service backed by ONNX Runtime. The Docker Compose setup includes an INT8 EfficientNet-Lite4 model and ImageNet labels so you can run predictions locally.

### [Pastry in Erlang](https://github.com/Harsha-Karimikonda/dosp_project_3)

A University of Florida team project that implements the Pastry peer-to-peer routing protocol in Erlang. The simulator routes object lookups across peers and reports the average hop count for successful requests.

## More work

- [Erlang/OTP Reddit API](https://github.com/Harsha-Karimikonda/dosp_project_4.2) — a team project with a `gen_server` backend and independent CLI clients that communicate over HTTP.
- [HPC Job Scheduler](https://github.com/Harsha-Karimikonda/ads_project) — a discrete-event scheduler in Python with a custom AVL tree and indexed heap for job updates and cancellations.
- [mini-inference-engine](https://github.com/Harsha-Karimikonda/mini-inference-engine) — an earlier lightweight LLM serving project.
- [Chonkie](https://github.com/Harsha-Karimikonda/chonkie) — open-source work on text chunking and embedding tooling for retrieval pipelines.

## Background

Previously, I worked on ML deployment and inference at Gramener. I earned my BTech in Electronics and Communication Engineering from NIT Raipur and authored a Taylor & Francis book chapter on machine learning and VLSI.
