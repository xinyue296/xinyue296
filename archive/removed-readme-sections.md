# Removed README sections

Archived on 2026-10-11. These were taken off the profile because WakaTime tracking had stopped and the stats cards undercounted work done outside this account.

To restore, move `wakatime_update.yml` back to `.github/workflows/` and paste the block below at the end of `README.md`.

<!--Github Status: start-->
<div align="left">
  <img height="160em" src="https://github-readme-stats-topaz-two-25.vercel.app/api?username=xinyue296&theme=react&show_icons=true&count_private=true&include_orgs=true&hide=contribs,issues" />
    &nbsp;&nbsp;&nbsp;
  <img height="160em" src="https://github-readme-stats-cindy-taos-projects.vercel.app/api/top-langs/?username=xinyue296&theme=react&count_private=true&include_orgs=true&layout=compact" />
</div>
<!-- Github Status: end-->

<!--START_SECTION:waka-->
![Code Time](http://img.shields.io/badge/Code%20Time-283%20hrs%2032%20mins-blue?style=flat)

**I'm a Night 🦉** 

```text
🌞 Morning                87 commits          ██░░░░░░░░░░░░░░░░░░░░░░░   07.92 % 
🌆 Daytime                430 commits         ██████████░░░░░░░░░░░░░░░   39.13 % 
🌃 Evening                490 commits         ███████████░░░░░░░░░░░░░░   44.59 % 
🌙 Night                  92 commits          ██░░░░░░░░░░░░░░░░░░░░░░░   08.37 % 
```
📅 **I'm Most Productive on Friday** 

```text
Monday                   150 commits         ███░░░░░░░░░░░░░░░░░░░░░░   13.65 % 
Tuesday                  148 commits         ███░░░░░░░░░░░░░░░░░░░░░░   13.47 % 
Wednesday                81 commits          ██░░░░░░░░░░░░░░░░░░░░░░░   07.37 % 
Thursday                 108 commits         ██░░░░░░░░░░░░░░░░░░░░░░░   09.83 % 
Friday                   224 commits         █████░░░░░░░░░░░░░░░░░░░░   20.38 % 
Saturday                 166 commits         ████░░░░░░░░░░░░░░░░░░░░░   15.10 % 
Sunday                   222 commits         █████░░░░░░░░░░░░░░░░░░░░   20.20 % 
```


📊 **This Week I Spent My Time On** 

```text
🕑︎ Time Zone: America/Toronto

💬 Programming Languages: 
No Activity Tracked This Week

🔥 Editors: 
No Activity Tracked This Week

💻 Operating System: 
No Activity Tracked This Week
```

🤖 **AI Coding This Week** 

```text
No AI Coding Activity Tracked This Week
```


 Last Updated on 11/10/2026 19:08:31 UTC
<!--END_SECTION:waka-->

## Long profile text

Archived on 2026-12-28, when the profile became short. Some facts here are out of date.

#### 💼 Recent experience
- **Software Engineer (Co-op) @ [Tetra Digital Group](https://tetradg.com)** · May 2025 – Aug. 2026<br>
  Event-driven backend services on AWS for digital-asset custody. I scaled a CSV export pipeline with keyset pagination and resumable parallel partitions, built an append-only audit log service in Go on NATS JetStream, replaced manual invoicing with a Step Functions pipeline, and debugged data-consistency issues down to root cause.

#### 🔭 Currently working on
- **ChartProof**, an independent accuracy auditor for AI medical scribes. An LLM judge checks each AI-written clinical note against the visit transcript, scored on a benchmark of notes with injected errors. *(code private)*
  - **Team project:** I built the data platform (S3 data lake, PostgreSQL warehouse, and a loader that quarantines bad batches), access control, and GitHub Actions CI, and reworked our Terraform to run the pipelines on ECS Fargate.
  - **Running it locally:** I'm testing whether a free open-weight model on a laptop can replace the cloud judge, so clinics never send patient data to a third party. My demo runs Qwen3.5-9B through Ollama with local Whisper on a 16 GB laptop and checks a note in about 10 to 30 seconds. It reliably catches wrong doses but still misses many speaker swaps, so next I'm measuring it on held-out visits and then distilling the cloud judge into it with LoRA.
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
