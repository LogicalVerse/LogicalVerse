<div align="center">

# Ayush Verma

**Software Engineer · AI Systems & Full-Stack Development**

M.S. Computer Science, Columbia University · New York, NY

[LinkedIn](https://www.linkedin.com/in/integralayush) · [Google Scholar](https://scholar.google.com/citations?user=fVd9aUQAAAAJ&hl=en) · [ORCID](https://orcid.org/0009-0009-0312-7000) · [Email](mailto:av3334@columbia.edu)

</div>

---

I build AI agents, full-stack products, and cloud services. My work spans customer discovery and product development, agent orchestration, and research on efficient language-model fine-tuning.

I'm completing my **M.S. in Computer Science at Columbia University**, graduating in **December 2026**, and hold a B.Tech. in Computer Science from **NSUT, Delhi**.

**Open to full-time software engineering, applied AI, and ML engineering roles starting January 2027.**

## Experience

**Spindle · Co-Founder & Founding Engineer**  
*May – August 2026*

Co-founded an AI copilot for fashion designers, building multimodal workflows for design creation, tech-pack documentation, and product lifecycle tasks. Built retrieval and persistent memory in Supabase, with source and version tracking, human approvals, rate limits, and token-cost controls. Led customer discovery with teams at five companies and deployed Dockerized services on AWS through GitHub Actions.

**Columbia University, Creative Machines Lab · Research Assistant**  
*February – May 2026*

Developed **AutoMode** under Prof. Hod Lipson, exploring how to allocate LoRA and direct base-weight updates dynamically during fine-tuning. Evaluated the approach across Gemma and Qwen models against parameter-efficient and full fine-tuning baselines.

**Battery Smart · Full-Stack Software Engineer, Full-Time Co-op**  
*February – July 2025*

Shipped React/TypeScript interfaces and Node.js APIs across three internal platforms. Built asset-upload tools, QR-based verification, reconciliation workflows, and operational dashboards.

## Selected Work

### AutoMode — Efficient Language-Model Fine-Tuning

A PyTorch framework that dynamically switches attention projections between LoRA adapters and direct base-weight updates using RMS gradient-norm scores.

- **73.49% vs. 69.07% GSM8K maj@3 accuracy** on Gemma-2-9B: a **4.42 percentage-point improvement** over LoRA r=32, evaluated across three seeds.
- **30.26 GB vs. 60.44 GB peak GPU memory** compared with full fine-tuning, with training time comparable to LoRA.
- Benchmarked across Gemma-2-2B/9B and Qwen2.5-3B-Instruct, including DoRA, AdaLoRA, and LISA-style baselines.

`Python` `PyTorch` `Transformers` `LoRA` `Model Evaluation`

### [Agent HQ — AI Code Review & Repair](https://github.com/BuildathonAgentHQ/HQ)

Built with a four-person team at a buildathon. Six Claude-powered agents handle review, fixes, tests, security, refactoring, and documentation.

I developed the core orchestrator, streamed agent output over WebSockets, and built a dependency-aware scheduler. Defined 15 shared Pydantic contracts to support parallel development across the team.

`Python` `FastAPI` `Claude API` `WebSockets` `Next.js` `TypeScript`

### [Formly — On-Device AI Fitness Coach](https://github.com/LogicalVerse/Formly-AI-Gym-Bro)

Built an Android fitness coach in 24 hours at a Snapdragon Hackathon. Tracks 33 body landmarks at 30+ FPS, counts repetitions, and scores exercise form on-device. Integrates Gemini-based visual feedback and spoken coaching cues.

`Kotlin` `Jetpack Compose` `MediaPipe` `Snapdragon NPU` `Gemini`

### The Friend Request — Distributed Microservices Backend

Designed seven independently deployable FastAPI services on GCP Cloud Run. Used API Gateway and Firebase Auth for access, Pub/Sub for asynchronous messaging, and Cloud SQL behind private VPC networking.

`FastAPI` `Docker` `GCP` `Pub/Sub` `MySQL` `Firebase Auth`

## Research

My research spans efficient LLM fine-tuning and secure distributed systems.

- **The Weights Must Flow: Dynamically Shifting Between LoRA and Base Updates for Efficient Fine-Tuning** — AAAI-27 submission, Phase 2 review as of October 2026.
- **Pseudonym Shuffling-Driven Blockchain and Autoencoder-Based Secure E-Healthcare Data Management** — Springer, International Journal of Information Security, 2025.
- **A Multilayered Trusted and Secure Surveillance with Frame Encoding, ML, and Hashgraph** — IEEE WINCOM, 2024.
- **Towards WRSN Security: Probabilistic Approach for Malicious Node Identification** — IEEE ITNAC, 2024.

[Google Scholar](https://scholar.google.com/citations?user=fVd9aUQAAAAJ&hl=en) · [ORCID](https://orcid.org/0009-0009-0312-7000)

## Technical Skills

| Area | Technologies |
| --- | --- |
| Languages | Python, TypeScript, JavaScript, C++, SQL, Kotlin |
| AI & ML | PyTorch, Transformers, LoRA/QLoRA/DoRA, RAG, agent orchestration, model evaluation, MediaPipe |
| Applications | React, Next.js, FastAPI, Node.js, Express.js, REST APIs, WebSockets |
| Data | PostgreSQL, MySQL, MongoDB, Redis, Supabase |
| Cloud & Delivery | AWS, GCP, Docker, GitHub Actions CI/CD |

## Competitive Programming

- **India Rank 30** — Amazon ML Challenge 2024
- **Global Rank 1627** — Google Code Jam 2023
- **Specialist** — [Codeforces](https://codeforces.com/profile/LogicalVerse)

[LeetCode](https://leetcode.com/LogicalVerse) · [Codeforces](https://codeforces.com/profile/LogicalVerse)

---

Interested in AI systems, developer tools, or bringing research into products? [Get in touch](mailto:av3334@columbia.edu).
