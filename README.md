# AI LLM Workbench

A personal AI engineering project focused on automated large language model deployment, GPU inference, and persistent AI workspaces.

## Overview

This project explores reproducible deployment of large language models using Ollama and Open WebUI on cloud GPU environments, including Kaggle and Thunder Compute.

## Features

- Automated Ollama and Open WebUI deployment
- Single-GPU and multi-GPU inference
- Support for 9B and 27B quantized language models
- GGUF Q5 and Q8 model support
- Multimodal image understanding
- Model and workspace backup and recovery workflow
- Encrypted backup design for persistent workspace data
- Remote access through secure tunnels

## Technology Stack

- Python
- Ollama
- Open WebUI
- Kaggle Notebooks
- NVIDIA Tesla T4 GPUs
- NVIDIA RTX A6000 48GB
- Cloudflare Tunnel
- GGUF Quantization

## Tested Environments

| Platform | GPU | Configuration |
|---|---|---|
| Kaggle | Dual Tesla T4 | 9B Q8 and 27B Q5 |
| Thunder Compute | RTX A6000 48GB | 27B Q8 |

## Project Goals

- Reduce repetitive cloud GPU setup procedures.
- Improve accessibility of self-hosted AI models.
- Explore efficient GPU resource utilization.
- Enable reproducible AI inference environments.
- Build persistent and privacy-conscious AI workspaces.

## Project Status

Active personal research and development.

The project is being developed and documented based on practical cloud GPU experiments.

## Future Development

- Improved deployment automation
- Automated GPU benchmarking
- Model switching and resource management
- Medical AI research applications
- Local and cloud hybrid deployment

## Security

Private credentials, API keys, personal conversations, and sensitive data are excluded from this public repository.
