# Hi, I'm Juan Pedro Perri Barreto

**AI / ML engineer in training** based in Rio de Janeiro, Brazil. Undergraduate at UFRJ (expected 2027).

- Data Engineering & AI intern at **EPE** (Brazil's energy research company), since Nov 2025
- Research on LLMs at **PEB/COPPE-UFRJ**: fine-tuning and evaluation, with a paper at Rio Oil & Gas
- Open to AI/ML engineering opportunities (remote)

## What I'm working on now

- **Fine-tuning and QLoRA**: adapting open LLMs to specific domains and measuring what actually improves
- **Model distillation**: transferring behavior from larger models into smaller, cheaper ones
- **MLOps** (studying): experiment tracking with **MLflow** and hyperparameter search with **Optuna**
- **ML engineering**: turning experiments into reproducible, tested, deployable code
- **blue-eyes**: a data-fusion project for maritime UAV detection (below)

## Selected projects

| Project | What it is |
|---|---|
| [yolo-blueeyes](https://github.com/perrijuan/yolo-blueeyes) | **Late fusion** of two detectors for maritime UAV imagery (YOLOv8s-Sea + YoloOW): spatial matching, a Dempster-Shafer-inspired conflict gate, then Weighted Boxes Fusion, feeding a tracker. F1 0.847 on SeaDronesSee val vs 0.784 for the best single detector (paired Wilcoxon by video, p = 0.003, n = 17). The repo also documents where fusion does *not* help (MVTD, K-fold). |
| [llm-ada-project](https://github.com/perrijuan/llm-ada-project) | Medical LLM experiments: zero-shot, 3-shot, 5-shot and LoRA fine-tuning across several seeds (Gemma, HuatuoGPT, MedGemma, Qwen), evaluated on MedQuAD / MedQA / PubMedQA with latency metrics. Built with Unsloth and TRL. |
| [pipeline-de-dados-para-a-sme-rj-](https://github.com/perrijuan/pipeline-de-dados-para-a-sme-rj-) | Hackathon with the Rio city government and Anthropic: data pipeline for daycare enrollment management (BigQuery, FastAPI, XGBoost risk model). |
| [Intelligent-Document-Processing-for-Receipts](https://github.com/perrijuan/Intelligent-Document-Processing-for-Receipts) | OCR + LLMs + AI agents that turn unstructured documents into structured data for data-engineering pipelines. |
| [Hackathon-IA-para-Oleo-e-Gas](https://github.com/perrijuan/Hackathon-IA-para-Oleo-e-Gas) | 1st place at an AI for Oil & Gas hackathon: physics-based neural network models plus a segmentation model. |
| [Gabriel-net](https://github.com/perrijuan/Gabriel-net-SegmentacaodeFaciesSismicas) | Seismic facies segmentation. GabrielNet (multimodal fusion) was accepted at WFD 2026, a workshop of SBBD 2026. |

## Stack

Python (pandas, NumPy, scikit-learn, XGBoost) | SQL, PostgreSQL, BigQuery, dbt, DuckDB, Polars | Spark / PySpark | LLMs: fine-tuning, RAG, embeddings, evaluation, vLLM | MLflow, Optuna | FastAPI, Docker, Git, GitHub Actions, Linux

## Links

- GitHub: [@perrijuan](https://github.com/perrijuan)
- YouTube: [@Perri-luar](https://youtube.com/@Perri-luar)
