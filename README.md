# Hi, I'm Ashwin

Incoming Software Engineer at Runpod (January 2027). Finishing my MS in ECE at Purdue in December. I work on LLM inference, fine-tuning and evals for agents, and data infrastructure.

### Inference and serving

- **[emberserve](https://github.com/ashwinsreedhar28/emberserve)**: LLM inference engine from scratch in PyTorch. Paged KV cache, prefix caching, continuous batching, CUDA graphs, OpenAI-compatible server. Matches vLLM throughput at 7B on the same GPU. On Runpod Serverless it cold-starts in 17 s on a host that already has the image, vs 148 s for worker-vllm v2.28.0.
- **[day0-ready](https://github.com/ashwinsreedhar28/day0-ready)**: when an open-weight model drops, build and test a Runpod Serverless vLLM worker for it within hours. A detector watches for new vLLM images every 30 minutes; one launch was picked up 19 s after the image was pushed and built unattended in 15 minutes.
- **[worker-vllm](https://github.com/runpod-workers/worker-vllm/pulls?q=is%3Apr+author%3Aashwinsreedhar28)** (upstream, 4 merged): [#351](https://github.com/runpod-workers/worker-vllm/pull/351) persists vLLM's torch.compile cache on the network volume, taking 40–60 s off Serverless cold starts (shipped in v2.29.0). [#361](https://github.com/runpod-workers/worker-vllm/pull/361) and [#363](https://github.com/runpod-workers/worker-vllm/pull/363) make a model that can't start answer with a clear error.

### Models and evals

- **[ft-lab](https://github.com/ashwinsreedhar28/ft-lab)**: GRPO fine-tuning toward a code review agent, built eval-first: a 189-task review bench, frontier-model baselines, and 4B/8B LoRA runs written up with their null results.
- **[shwin-bench](https://github.com/ashwinsreedhar28/shwin-bench)**: SWE-bench-style benchmark from bug fixes in my own repos. 42 validated tasks from fixes newer than any current model's training data, with an old-SWE-bench control set to measure memorization.
- **[dissident](https://github.com/ashwinsreedhar28/dissident)** (formerly `persona-lab`): bf16 refusal-direction extraction, weight editing, and mechanistic verification across dense, hybrid-attention, post-RMSNorm, and MoE models, with public checkpoints up to 48B. Fixed the GPT-OSS-20B reasoning-channel failure with post-analysis extraction, rollout selection, and biprojection (95/100 → 0/100 JBB `Qwen3Guard-Gen-4B` refusals, 8/50 → 0/50 benign over-refusals, 0.0933 held-out KL).

### Data

- **[serverless-lakehouse](https://github.com/ashwinsreedhar28/serverless-lakehouse)**: medallion pipeline over my Runpod Serverless data. Built on Spark + Delta, ported to Snowflake + dbt with all 8 gold tables matching row for row, with the Runpod API as a live source. [Dashboard](https://huggingface.co/spaces/ashwin-sreedhar/serverless-lakehouse)

### Apps

- **[Pulse](https://github.com/ashwinsreedhar28/Pulse)**: local-first news and market monitoring desktop app, ~60k lines of TypeScript (Electron, React, SQLite) with local and hosted LLM scoring.
- **[Aether](https://github.com/ashwinsreedhar28/Aether)**: voice-driven personal desktop environment: window manager, voice assistant, and an HMAC-signed mesh where one manifest decides what can talk to what.

### Stack

Python · TypeScript · SQL · PyTorch · vLLM · TRL · Spark · Delta Lake · Snowflake · dbt · Docker · Kubernetes · Runpod Serverless

Previously Platform Developer at E&J Gallo.

[LinkedIn](https://www.linkedin.com/in/ashwinsreedhar) · [Hugging Face](https://huggingface.co/ashwin-sreedhar) · ashwin.sreedhar2003@gmail.com
