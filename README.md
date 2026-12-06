# Hi, I'm Nikhil Arora

I build software and machine-learning systems that are measurable, debuggable, and useful beyond a demo.

I recently completed an M.S. in Computer Engineering at NYU. My work spans distributed training, GPU performance, retrieval and evaluation, backend/data workflows, and embedded systems. I am currently looking for early-career software engineering, ML systems, applied AI, and data infrastructure roles.

[Portfolio and case studies](https://nikhildinesharora.github.io/) | [LinkedIn](https://www.linkedin.com/in/nikhildinesharora)

## Selected work

| Project | What I built | Evidence |
| --- | --- | --- |
| [ReconcileOps](https://github.com/nikhildinesharora/reconcile-ops) | Java/Spring Boot APIs and a React/TypeScript review workbench comparing internal payment records, simulated processor events, and bank CSV receipts. Persistent inbox, replay-conflict detection, partial refunds, explicit fees, and audit evidence. | **82 ordinary backend checks**; **2 application-restart scenarios on file H2 and PostgreSQL**; **1,248 seeded synthetic batch cases**. [Passing CI](https://github.com/nikhildinesharora/reconcile-ops/actions/runs/47682449106) / [Case study](https://nikhildinesharora.github.io/#reconcile-ops) |
| [Distributed ML Training](https://github.com/nikhildinesharora/Distributed_AI_Training) | Cross-platform leader/worker training with registration, heartbeats, reconnection, benchmark-weighted sharding, and synchronized PyTorch Distributed execution. | macOS/Windows; MNIST federated averaging and CIFAR-10 all-reduce. Worker loss during a synchronized run requires a restart. |
| [GPU-Efficient BERT Fine-Tuning](https://github.com/nikhildinesharora/BERT-FineTuning-SQuAD-CUDA) | Controlled SQuAD v2 experiments across SDPA, `torch.compile`, dynamic padding, LoRA, BitFit, layer freezing, 8-bit AdamW, and checkpointing. | Dynamic padding: **43.9 to 51.6 samples/s; F1 76.6 to 77.2**. Separate memory trials: **20-32% less VRAM vs. SDPA/compile**, with speed/quality costs documented. |
| [Net-RAG](https://github.com/nikhildinesharora/Net-RAG) | Open-set intrusion detection with calibrated classifiers, Chroma retrieval, reranking, and evidence-grounded local LLM explanations. | Held-out-family recall: **1.6% to 68.8%**, with **25.7% false-unknown rate on known malicious flows**. Detection metrics, not LLM answer-quality scores. |
| [Music Promotion Experiment Lab](https://github.com/nikhildinesharora/music-promotion-experiment-lab) | BigQuery/dbt/SQL pipeline, metric contracts, randomized-trial simulation, confidence intervals, power/MDE, guardrails, Tableau workbook, and product memo. | **5 dbt models; 38 BigQuery tests passed**. Public Last.fm history provides context; promotion assignments and outcomes are **simulated**, not observed campaign lift. [Dashboard](https://nikhildinesharora.github.io/music-promotion-experiment-lab/) |
| [Egocentric World Memory](https://github.com/nikhildinesharora/Egocentric-World-Memory) | Pose-aligned OpenCLIP memory over real and NeRF-rendered views for language-based spatial retrieval. | Doorway-query concentration at K=5: **0.106 real vs. 0.357 random baseline** |
| [RV32I Processor Simulator](https://github.com/nikhildinesharora/Risc-V-Simulator) | Single-stage and five-stage processor simulation with forwarding, hazard handling, cycle traces, and CPI/IPC reporting. | Reproducible sample programs and reference outputs |
| [Embedded Sentry](https://github.com/nikhildinesharora/Embedded-Sentry) | Gesture-based access control on an STM32F429I using gyroscope input, a touchscreen interface, multithreaded sensor handling, and LED feedback. | Mbed/PlatformIO implementation and hardware demo |

ReconcileOps is a **working local prototype with synthetic data**, not a deployed financial service. Its separately reported million-payment benchmark measures the in-memory engine, not end-to-end throughput. No live bank connection, connected LLM, or customer deployment is claimed.

The [restart tests](https://github.com/nikhildinesharora/reconcile-ops/blob/main/docs/process-recovery.md) exposed lost acknowledged events under local H2 delayed writes. Fixed the setting and checked that stored evidence and balances survive application force-kill and replay. This does not test database crashes or power loss.

## Tools I use

- **Languages:** Python, SQL, Java, TypeScript, C/C++, Bash
- **ML and systems:** PyTorch, PyTorch Distributed, CUDA, Hugging Face, scikit-learn, Spark
- **Backend and web:** Spring Boot, React, FastAPI, Flask, REST APIs
- **Data:** PostgreSQL, H2, BigQuery, dbt, pandas, NumPy
- **Testing and infrastructure:** JUnit, pytest, GitHub Actions, Micrometer/Prometheus metrics, Git, Docker configuration, Linux, AWS fundamentals, Tailscale

## How I work

I like experiments with explicit baselines, failure checks, and honest tradeoffs. That means keeping negative results when they teach something, validating model gains against leakage, and treating reliability and observability as part of the system rather than cleanup work.

Based in New York and open to relocation. Connect with me on [LinkedIn](https://www.linkedin.com/in/nikhildinesharora).
