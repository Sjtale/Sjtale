### Hi, I'm Jintao Song

MSc student at Shanghai University, working on LLM inference and GPU kernel optimization.

**Open-source contributions**

- **vLLM** [#73003](https://github.com/vllm-project/vllm/pull/73003) (merged): tuned FP8 fused MoE kernel configs for Qwen3-30B-A3B on RTX 4090
- **vLLM** [#73068](https://github.com/vllm-project/vllm/pull/73068) (draft): larger prefill tile for Triton attention with an FP8 KV cache, 23% lower TTFT on 30K-token prompts on RTX 4090
- **SGLang** [#56679](https://github.com/sgl-project/sglang/pull/56679) (in review): M-aware default tile for block-FP8 GEMM, 63% higher single-concurrency throughput on Qwen3-8B-FP8 on RTX 4090

**Projects**

- [nano-vllm](https://github.com/Sjtale/nano-vllm): my fork, adding chunked prefill scheduling, tensor parallel optimization, PD disaggregation and FP8 KV cache
- [pangu](https://github.com/Sjtale/pangu): model compression and inference acceleration for Pangu-Weather
