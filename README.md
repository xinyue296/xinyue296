## Hi there, I'm Cindy 👋

I'm a CS and Statistics student at the University of Toronto (graduating May 2027) and a software engineer who likes systems that hold up at scale. I just finished a co-op building backend and distributed systems for a regulated fintech, and now I'm digging deeper into performance, systems, and ML.

#### 💼 Recent experience
- **Software Engineer (Co-op) @ [Tetra Digital Group](https://tetradg.com)** · May 2025 – Aug. 2026<br>
  Event-driven backend services on AWS for digital-asset custody. I scaled a CSV export pipeline with keyset pagination and resumable parallel partitions, built an append-only audit log service in Go on NATS JetStream, replaced manual invoicing with a Step Functions pipeline, and debugged data-consistency issues down to root cause.

#### 🔭 Currently working on
- **ChartProof**, my capstone, an independent accuracy auditor for AI medical scribes. An LLM judge checks each AI-written clinical note against the visit transcript, and we score it on a benchmark of notes with injected errors. I designed our S3 data lake and PostgreSQL warehouse, and I own the database, the loader that quarantines bad batches, access control, and our GitHub Actions CI. I also reworked the team's Terraform to run the pipelines on ECS Fargate. *(team project, code private to the course)*
- **ChartProof, fully local**, my follow-up after the course: can a free open-weight model on a laptop stand in for the cloud judge, so clinics never send patient data to a third party? I compared open-weight models for laptop, workstation, and server hardware, and built a demo that runs Qwen3.5-9B through Ollama with local Whisper on a 16 GB laptop, checking a note in about 10 to 30 seconds. It reliably catches wrong doses but still misses many speaker swaps, so next I'm measuring it on held-out visits and then distilling the cloud judge into it with LoRA.
- **AI Marketing Agent**, a multi-tenant agentic platform for marketing teams. I led experiments comparing a LangGraph supervisor with a single-loop agent, which did better on outcome checks with fewer tokens, proposed replacing it, and defined a memory eval for learning from reviewer edits.

#### 🌱 Currently learning
ML systems and performance, local LLMs and model distillation, on-device and hardware-aware ML, and voice and music AI. I'm most excited by AI products that help people in daily life.

#### 🛠️ Tech I work with
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![NATS](https://img.shields.io/badge/NATS-27AAE1?style=flat&logo=natsdotio&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white)

#### 🧩 Earlier projects
- **[WasedaTime](https://wasedatime.com)**, an open-source campus web app used by Waseda University students. As a web developer and PM, I co-designed redesigns in Figma and shipped UI refinements in React and TypeScript.
- **[Dr. Mario in MIPS assembly](https://www.cindytaoxy.com/projects/DrMario)**, a playable falling-block puzzle game in about 3,000 lines of assembly, driving a memory-mapped bitmap display and keyboard from a frame-based game loop with every register and stack frame managed by hand. *(course project, code private, write-up on my site)*
- **[UHelper](https://github.com/christianjokhaji/UHelper)**, a Discord bot in Java built as a UofT team course project. I built the recipe suggestion feature on the EDAMAM API, deployed the bot on AWS EC2 with PM2, and automated its releases through GitHub webhooks.

#### 📫 Find me
[cindytaoxy.com](https://cindytaoxy.com) · [LinkedIn](https://www.linkedin.com/in/cindytao-xy) · cindytao[dot]xy[at]outlook[dot]com

- 😄 Pronouns: she/her
- 🐱 Fun fact: cat person! I paddle with a Toronto dragon boat team, sing with the Hart House Singers, and love trying new food, wandering the city, and taking photos.
