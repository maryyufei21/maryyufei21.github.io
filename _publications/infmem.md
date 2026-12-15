---
title: "Infmem: Unified and Adaptive Memory Management for LLM Inference"
collection: publications
category: under_submission
pinned: true
permalink: /publication/infmem
excerpt: 'Dynamic GPU memory reallocation and offloading for memory-limited LLM inference'
date: 2026-10-01
venue: ''
slidesurl: ''
paperurl: ''
citation: 'Yufei Gao, Shaoting Feng, Yi Pan, Kan Zhu, Ziren Wang, Baris Kasikci, Stephanie Wang'
---

With growing model sizes and context lengths, inference for large language models (LLMs) in memory-limited settings is increasingly important. Current serving engines statically allocate memory across model weights, KV cache and activations, and use a static offloading policy when memory is limited. Because different workloads have different optimal memory allocations and offloading policies, static memory configuration leads to significant performance loss when serving variable workloads. Infmem is a unified memory management system that dynamically offloads and reallocates engine memory as the workload changes.
