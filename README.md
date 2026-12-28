<div align="center">

# Akash Dutta

**Senior AI / ML Engineer**

Retrieval systems · LLM evaluation · production ML infrastructure

[![Email](https://img.shields.io/badge/Email-akashdutta1030hr%40gmail.com-555?style=flat-square&logo=gmail&logoColor=white)](mailto:akashdutta1030hr@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-akashdutta1030hr--beep-181717?style=flat-square&logo=github)](https://github.com/akashdutta1030hr-beep)

</div>

---

I build the parts of an applied AI system that decide whether it works in production: retrieval whose quality is measured, evaluation that reports uncertainty, and services that stay up when the model API does not.

## Selected projects

| Project | What it is | Built with |
|---|---|---|
| [**lattice**](https://github.com/akashdutta1030hr-beep/lattice) | Hybrid retrieval, RAG and evaluation implemented from first principles: BM25, dense index, Reciprocal Rank Fusion, nDCG / MRR with bootstrap confidence intervals and paired tests | Python |
| [**forge-gateway**](https://github.com/akashdutta1030hr-beep/forge-gateway) | OpenAI-compatible gateway that adds authentication, per-principal rate limits and a circuit breaker in front of any chat-completions upstream, using only the standard library | Go |
| [**Fine-tuning**](https://github.com/akashdutta1030hr-beep/Fine-tuning) | Side-by-side comparison of LoRA, QLoRA, prefix tuning and prompt tuning on Qwen3-0.6B | PyTorch · PEFT |
| [**Dyck_Task**](https://github.com/akashdutta1030hr-beep/Dyck_Task) | Synthetic Dyck-language dataset with step-by-step reasoning traces, plus a LoRA fine-tuning and inference pipeline for formal-language evaluation | Python · Unsloth |

## Focus

- **Retrieval** — lexical, dense and hybrid search; rank fusion and reranking
- **Evaluation** — nDCG, MRR, Recall@k, bootstrap intervals, paired significance tests
- **Fine-tuning** — parameter-efficient methods (LoRA, QLoRA, PEFT) and synthetic data design
- **LLM infrastructure** — authentication, rate limiting, circuit breakers, observability

## Decentralized AI

I also work on Bittensor subnets, where models and agents compete on open benchmarks: language-model pretraining and LoRA fine-tuning, robotics policies, and coding agents. That work covers training pipelines, local evaluation before submission, and live monitoring dashboards.

## How I work

- Measure retrieval before generation
- Report uncertainty, not a single accuracy number
- Prefer small, readable code over layers of frameworks
- Build the production path first — authentication, load shedding, tracing — then tune the model

## Stack

**Languages** Python · Go · JavaScript · Java
**ML** PyTorch · Hugging Face PEFT · Unsloth · NumPy
**Tooling** Docker · GitHub Actions · pytest

## Contact

[akashdutta1030hr@gmail.com](mailto:akashdutta1030hr@gmail.com)
