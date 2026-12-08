# Rajath John Bosco

I’m a lead software engineer at JPMorgan Chase in New York. I built a tool for business leaders to ask questions about cloud spending and added a check for each figure it returns. Before that, I worked on equities P&L and trade-data pipelines at Goldman Sachs.

## Selected projects

These are independent, AI-assisted projects, separate from my employer work.

### AgentSLA · Reliability for tool-calling agents

AgentSLA records why a tool call was allowed or blocked and saves the inputs with that decision. I replayed 60 deterministic traces on CPU and rebuilt the report from the saved rows. Live-model calls have a separate inspection path. [Run the deterministic example](https://github.com/jrajath94/agentsla/blob/f171e57faecb7b896f12c379b2df8545b3c888ad/README.md#evidence)

### GoodputLab · First-token and inter-token latency in split serving

In a 54-cell vLLM sweep serving Qwen2.5-7B-Instruct, splitting prefill and decode across two active H100s increased mean time to first token from about 900 to 1,034 ms and decreased mean inter-token latency from 8.8 to 8.3 ms compared with one active colocated H100. The 18 comparisons match on request rate and workload class and use different seeds across topologies. The historical rate unit is unresolved, so cost per request remains unknown. [Run notes and data](https://github.com/jrajath94/goodputlab/blob/78be584c1e73eeb49d8fdb29a0e19f818dd723c8/bench/results/runpod_v12/README.md) · [Verification](https://github.com/jrajath94/goodputlab/pull/1)

### DraftForge · Measuring an EAGLE-3 draft head

Across three A100 training seeds for a Qwen3-4B target, the draft heads averaged 68.7% greedy token agreement on teacher-forced held-out contexts, with a 1.0 percentage point standard deviation. The serving grid has zero observations. Online acceptance, inter-token latency and serving speedup remain unmeasured. [Evaluation files](https://github.com/jrajath94/draftforge/tree/78887e4e218a4f5e306ad4cc621f324f8d0b0a16/results/eval) · [Serving comparison method](https://github.com/jrajath94/draftforge/blob/78887e4e218a4f5e306ad4cc621f324f8d0b0a16/README.md#serving-comparison-inputs)

### Agent Checkpoint Replay · Recovering a tool run after a crash

A process-kill demo using deterministic mock tools resumed from a checkpoint to the same final state and action sequence as the uninterrupted run across 20 steps. The recovery code validates the durable log before repairing a damaged tail. Tools that cause external side effects need their own idempotency or reconciliation strategy. [Run the demo](https://github.com/jrajath94/agent-checkpoint-replay/blob/9551f07460425ade4a61ff2896e56e01c01b1019/README.md#try-it) · [Verification](https://github.com/jrajath94/agent-checkpoint-replay/pull/1)

### RAG Chunking Eval · What reaches the generator?

I tried four ways of splitting documents on the same 60 SQuAD v2 questions. Hierarchical chunks put all the supporting evidence in the top five on 55 questions, up from 48 with fixed windows. Normalized exact answers went from 36 to 38. [Run the comparison](https://github.com/jrajath94/rag-chunking-eval/blob/9bc431ad052082b3b9fd99b1fbe85b14f760dab0/README.md#paired-comparison) · [Per-question data](https://github.com/jrajath94/rag-chunking-eval/blob/9bc431ad052082b3b9fd99b1fbe85b14f760dab0/results/results.json)

### Super-Learning · A notes API and its data model

This study-notes prototype has FastAPI routes to list, edit and delete notes. The PostgreSQL schema links each note to its user and content source, then stores its chunks separately. [Read the handlers](https://github.com/jrajath94/super-learning/blob/421ad75fa96c32fddb1254598cd34b75221257bd/app/api/v1/routes/notes.py) · [Inspect the schema](https://github.com/jrajath94/super-learning/blob/421ad75fa96c32fddb1254598cd34b75221257bd/supabase/schema.sql)

## Other projects

**DPO Lab.** In one run on Qwen2.5-1.5B-Instruct, a single blinded model judge preferred the fine-tuned model in 54.2% of 400 comparisons from 200 prompts presented in both orders. The reported 95% Wilson interval was 49.4%–59.1%. A dependency mismatch prevented the MMLU regression check. [Evaluation method and limits](https://github.com/jrajath94/dpo-lab/blob/ed6f4cf2e199b9a9a3a8e3bbde7cee6222feec5f/README.md#evals-and-how-to-read-each-number)

- [Adversarial Prompt Suite](https://github.com/jrajath94/adversarial-prompt-suite) · [BPE Tokenizer](https://github.com/jrajath94/bpe-tokenizer) · [Distributed KV Store](https://github.com/jrajath94/distributed-kv-store)
- [JAX Transformer](https://github.com/jrajath94/jax-transformer-impl) · [Triton Inference Kernels](https://github.com/jrajath94/triton-inference-kernels) · [Orderbook Simulator](https://github.com/jrajath94/orderbook-simulator)
- [Attention Kernel CUDA](https://github.com/jrajath94/attention-kernel-cuda) · [Fault-Tolerant Training](https://github.com/jrajath94/fault-tolerant-training) · [Model Quantization Lab](https://github.com/jrajath94/model-quantization-lab)

## Technical scope

- Professional engineering across Python, SQL, Java, TypeScript, AWS, Kafka, distributed systems, developer platforms, retrieval systems, guarded text-to-SQL and React.
- Independent systems work across LLM evaluation, agent reliability, RAG and inference benchmarking with PyTorch, JAX, CUDA, Triton, vLLM and SGLang, plus tooling with Kubernetes, Docker, FastAPI, DuckDB, Prometheus and Grafana.

## Writing and contact

- [Reliability contracts for tool-calling agents](https://www.rajathjohn.com/writing/agentsla-reliability-contracts-for-tool-calling-agents)
- [Measuring EAGLE-3 before claiming a speedup](https://www.rajathjohn.com/writing/draftforge-measuring-eagle3-before-claiming-speedups)
- [When disaggregated LLM serving does not win](https://www.rajathjohn.com/writing/goodputlab-when-disaggregated-serving-does-not-win)

[Website](https://www.rajathjohn.com/) · [More writing](https://www.rajathjohn.com/writing) · [LinkedIn](https://www.linkedin.com/in/rajathj/) · [Email](mailto:rajathjohnbosco@gmail.com)
