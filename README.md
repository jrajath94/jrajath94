# Rajath John Bosco

Vice President, Lead Software Engineer at JPMorgan Chase in New York. My work includes guarded text-to-SQL for financial analysis, hybrid retrieval for engineering teams, and observability for incident investigation.

Previously: quantitative development at Goldman Sachs, product security engineering internship at NVIDIA, and transaction monitoring and automation at Visa.

## Start here

- **Agent reliability:** [AgentSLA](https://github.com/jrajath94/agentsla) for traceable tool calls; [checkpoint replay](https://github.com/jrajath94/agent-checkpoint-replay) for a reproducible crash and restore demo.
- **Inference performance:** [GoodputLab](https://github.com/jrajath94/goodputlab) for an H100 serving tradeoff with a negative result; [DraftForge](https://github.com/jrajath94/draftforge) for measured offline draft-head agreement, with no online speedup claimed.
- **Evaluation:** [RAG chunking study](https://github.com/jrajath94/rag-chunking-eval) for a small controlled retrieval comparison, including a documented metric artifact.

These are independent, AI-assisted projects, separate from my employer work. The linked repositories document the workloads, results, and measurement limits.

## Current systems work

| Project | Evidence available in the repository |
| --- | --- |
| [AgentSLA](https://github.com/jrajath94/agentsla) | Reliability runtime for tool-calling agents with policy gates, numeric verification, execution budgets, append-only traces, and deterministic replay for deterministic adapters. |
| [DraftForge](https://github.com/jrajath94/draftforge) | EAGLE-3 draft-head training and evaluation pipeline. Three A100 seeds measured 68.7% +/- 1.0% held-out greedy agreement; serving inter-token latency remains explicitly unmeasured pending a weight-schema adapter. |
| [agent-checkpoint-replay](https://github.com/jrajath94/agent-checkpoint-replay) | Checkpoint, restore, and deterministic replay for long-running tool-calling agent runs. Real kill -9 crash demo with byte-identical resume (20/20 steps); 14/14 tests green; ~480 lines of standard-library Python. |
| [GoodputLab](https://github.com/jrajath94/goodputlab) | SLO-aware control plane and benchmark rig for vLLM. A 54-cell dedicated-H100 sweep retained the negative result that disaggregation slightly improved mean inter-token latency but lost on time to first token and hardware cost for the measured 7B setup. |
| [dpo-lab](https://github.com/jrajath94/dpo-lab) | Honest DPO fine-tuning experiments at weekend scale. Run 6 on Qwen2.5-1.5B-Instruct with ultrafeedback_binarized measured a 54.2% held-out win rate over the base model (n=400, 95% Wilson CI [0.494, 0.591]), independently verified; the MMLU guard failure is documented as a known limit. |
| [rag-chunking-eval](https://github.com/jrajath94/rag-chunking-eval) | RAG chunking evaluation harness on SQuAD v2 (60-question dev slice). Recall@5: hierarchical 0.917 > semantic 0.867 > fixed-500-100 0.817 > fixed-500-0 0.800; near-zero faithfulness scores are documented as a metric artifact, not a finding. |

## Additional verified implementations

| Project | Scope |
| --- | --- |
| [bpe-tokenizer](https://github.com/jrajath94/bpe-tokenizer) | BPE and WordPiece implementations with 144 locally passing tests. |
| [adversarial-prompt-suite](https://github.com/jrajath94/adversarial-prompt-suite) | Prompt-injection and jailbreak evaluation across six attack categories with 93 locally passing tests. |
| [distributed-kv-store](https://github.com/jrajath94/distributed-kv-store) | Distributed key-value store focused on storage, replication, and recovery behavior, with 79 locally passing tests. |

Other public implementations cover Triton and CUDA attention kernels, functional JAX transformers, tokenization, checkpoint recovery, model evaluation, and quantitative systems. Their repositories should be treated as implementation evidence; hardware-dependent performance claims require the environment described in each project.

## Repository index

- [Adversarial Prompt Suite](https://github.com/jrajath94/adversarial-prompt-suite) · [BPE Tokenizer](https://github.com/jrajath94/bpe-tokenizer) · [Distributed KV Store](https://github.com/jrajath94/distributed-kv-store)
- [JAX Transformer](https://github.com/jrajath94/jax-transformer-impl) · [Triton Inference Kernels](https://github.com/jrajath94/triton-inference-kernels) · [Orderbook Simulator](https://github.com/jrajath94/orderbook-simulator)
- [Attention Kernel CUDA](https://github.com/jrajath94/attention-kernel-cuda) · [Fault-Tolerant Training](https://github.com/jrajath94/fault-tolerant-training) · [Model Quantization Lab](https://github.com/jrajath94/model-quantization-lab)

## Technical scope

- Employer-backed engineering: Python, SQL, Java, TypeScript, AWS, Kafka, distributed systems, developer platforms, retrieval systems, guarded text-to-SQL, and React at JPMorgan Chase and Goldman Sachs.
- Independent ML systems: AI agents and reliability, large language model evaluation, RAG, speculative decoding, inference benchmarking, PyTorch, JAX, CUDA, Triton, vLLM, and SGLang.
- Independent systems tooling: API development, Kubernetes, Docker, FastAPI, DuckDB, Prometheus, and Grafana.

## Writing

- [Reliability contracts for tool-calling agents](https://www.rajathjohn.com/writing/agentsla-reliability-contracts-for-tool-calling-agents)
- [Measuring EAGLE-3 before claiming a speedup](https://www.rajathjohn.com/writing/draftforge-measuring-eagle3-before-claiming-speedups)
- [When disaggregated LLM serving does not win](https://www.rajathjohn.com/writing/goodputlab-when-disaggregated-serving-does-not-win)

More at [rajathjohn.com/writing](https://www.rajathjohn.com/writing).

Contact: rajathjohnbosco@gmail.com | linkedin.com/in/rajathj
