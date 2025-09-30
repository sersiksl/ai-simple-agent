# ai-simple-agent

## LLM in a Container
Building a minimal Python server (FastAPI) around the llama.cpp library—is the industry best practice for running own LLM (local, embeded, edge ...):
* It provides a clean REST API endpoint (e.g., /v1/generate).
* It allows direct control over the LLM loading (CPU vs. GPU, quantization), which is vital for your cost analysis.
* It is optimized for the specific JSON output required for Function Calling.

### 🐪 What is llama.cpp?
* C++ implementation of Meta’s LLaMA and similar transformer models.
* Created by Georgi Gerganov, originally to run LLaMA on MacBooks with Apple Silicon (M1/M2/M3) efficiently.
* Now supports cross-platform (Linux, Windows, macOS) and a wide range of models beyond LLaMA (Mistral, Falcon, Gemma, Phi-2, etc.).
* Main goal: run LLMs efficiently on consumer hardware (CPUs and small GPUs) by leveraging quantization.

### ✨ Key Features of llama.cpp
1. Quantization support
* Run models in compressed form (Q2, Q3, Q4, Q5, Q8, etc.), reducing VRAM/RAM needs.
* Example:
    * Mistral 7B FP16 = ~13 GB → needs a high-end GPU.
    * Mistral 7B Q4 = ~4 GB → runs on a MacBook Air CPU.
2. Hardware acceleration
* Apple Silicon (Metal), NVIDIA CUDA, AMD ROCm, Intel oneAPI.
* Also very efficient on pure CPU — which makes it cheap in cloud deployments.
3. Cross-platform
* Works on macOS, Linux, Windows, even Raspberry Pi.
* Very portable: just a small C++ binary + model file.
4. Wide model support
* .gguf format → standard file format for quantized models (successor to GGML).
* Hugging Face hosts hundreds of GGUF models.
* Supported families: LLaMA 1/2/3, Mistral, Mixtral, Falcon, Gemma, Yi, Phi-2, and more.
5. Performance
* Optimized for low latency inference on CPUs/consumer GPUs.
* Supports batching, streaming tokens, and GPU offloading of layers.
6. Extensible tooling
* Has simple CLI (main) for prompts.
* Ecosystem:
    * bindings for Python, Go, Rust, JavaScript, Swift.
    * Projects like llama-cpp-python expose it as a Python package.
    * Basis for higher-level runtimes like Ollama, LM Studio, Jan, GPT4All.

### ⚡ Example: Run with CLI
```
./main -m models/mistral-7b-q4.gguf -p "Write a haiku about autumn."
```
Streaming output, just like ChatGPT.

### 📦 Typical Sizes (7B models)
* FP16: ~13 GB
* Q4: ~4 GB
* Q5: ~5–6 GB
* Q8: ~8–9 GB
(So you can pick trade-off between speed/accuracy vs. RAM usage.)
