# Sean Fitzgerald

**Entrepreneur and builder** in Huffman, Texas.

I build practical software: live products, AI systems, automation, and data tools. Before this work I founded and operated an ambulance company that grew from one ambulance to 21 ambulances and 134 employees. That operator's mindset — systems, teams, pressure, and follow-through — still shapes how I design and ship software.

---

## Featured work

### [Redfish Radar](https://redfishradar.com) — fishing conditions for the Texas Gulf Coast

[redfishradar.com](https://redfishradar.com) · [Live app](https://app.redfishradar.com)

I designed and built **Redfish Radar**, a phone-first web app that puts tide, wind, water temperature, current, and light on one screen so anglers can plan a wade or a launch before they leave the ramp. It is live for the entire Texas Gulf Coast, from Sabine Lake to South Padre and the Lower Laguna Madre.

What it includes:

- An animated current map from NOAA's ocean forecast model, colored by surface water temperature, with a timeline through a +10 hour forecast
- A 0–100 **Tailing Hotspots** score for each flat (tide stage, wind, water temp, light, and current), with the reasons spelled out — a heuristic, not a guarantee
- A tides view that plots NOAA predictions against observed water levels, plus NWS hourly wind
- Public fishing reports, refreshed daily
- A member Crew Log for catches

The public site and installable app (add to the home screen from Safari or Chrome; it is not an App Store download) are at the links above. I built the app as a JavaScript PWA with a Python data pipeline that pulls NOAA Tides & Currents, the NOAA ocean forecast, and National Weather Service forecasts, hosted with Firebase and Cloudflare.

### [FitzWave Media](https://fitzwavemedia.com) — long videos into short-form clips

[fitzwavemedia.com](https://fitzwavemedia.com) · [sean@fitzwavemedia.com](mailto:sean@fitzwavemedia.com)

I founded **FitzWave Media**, a short-form media studio that turns streams and long videos into 9:16 clips, then captions and posts the best moments. The studio offers campaign clipping for a launch date, a monthly clipping desk for creators who already have the long footage, and content strategy and scripts written for the edit.

Captions go out in English and nine more languages (Spanish, French, German, Arabic, Japanese, Korean, Vietnamese, Traditional Chinese, and Filipino), with others on request. I designed and built the public studio site in Astro, TypeScript, and Tailwind CSS, and host it on Cloudflare Pages.

---

## Focus

- Live products and operator tools (conditions apps, media workflows, dashboards)
- AI systems: agents, orchestration, RAG, and local models
- Cloud, data pipelines, and automation
- Futures research (ES/MES), with research, paper trading, and live execution kept strictly separate

---

## Currently building

These are active personal systems, kept separate from the shipped products above.

**Jarvis Command Center** is the mission-control interface for a collection of AI-powered workers: assign tasks, review approvals, monitor costs and health, and keep project memory in one place, with a long-term goal of a persistent, voice-enabled command center across desktop, mobile, local servers, and cloud.

**AI-Jarvis-2.0** is a local-first AI operating system and orchestration platform for persistent, project-aware, multi-agent work — routing tasks, maintaining context, enforcing budgets and approvals, and running local or cloud models.

**Jarvis AI Trading** is a research platform for algorithmic trading: market data, strategy research, backtesting, signal generation, and dashboards. Current focus is futures research, particularly the Micro E-mini S&P 500 (MES), with honest cost assumptions and a hard line between research, paper trading, and live execution.

**Government Contract Intelligence**, the **Opportunity Engine**, and the **Alpha Engine SDK** are a research stack for turning public award and company data (including sources such as USAspending, Department of Defense announcements, and SEC identifiers) into structured, evidence-backed opportunity signals, with a shared format so later engines can plug into the same pipeline.

---

## Past projects

Public repos chosen for substance and recent work. Learning builds from [NextWork](#nextwork-learning-portfolio-proof-of-learning) are listed in their own section below, not here.

| Project | What it is |
|---|---|
| [AI Gmail Manager V3](https://github.com/SFitz911/Ai_Gmail_ManagerV3) | AI-powered Gmail manager: classification, labeling, analytics, and a local email assistant |
| [Ai-Agent-Desktop](https://github.com/SFitz911/Ai-Agent-Desktop) | Fully offline multimodal RAG agent (PDFs, OCR, speech-to-text, Ollama, FAISS) that stays on the desktop |
| [Wolfpack Recall (Cognee hackathon)](https://github.com/SFitz911/Cognee-Hackathon-Team-Cloud-Sailor) | Playable knowledge-graph mystery built with Team Cloud Sailor for the Cognee × WeMakeDevs hackathon |
| [Mozart Dueling AI V10](https://github.com/SFitz911/Mozart_Dueling_AI_V10) | Dual-model evaluation engine that compares AI outputs head-to-head and auto-judges quality |
| [Mozart R2D2](https://github.com/SFitz911/Mozart_R2D2) | Self-rebuilding AI DevOps agent for Linux GPU clouds, designed for destroy-and-rebuild cycles |
| [TechAssist AI](https://github.com/SFitz911/techassist-ai) | Technical assistance app for job management, photo-based parts identification, maps, and invoicing |
| [kings-trading-algo](https://github.com/SFitz911/kings-trading-algo) | Long-only Bitcoin paper-trading bot for Alpaca, with an RSI signal and a live desktop dashboard |
| [pandas-ta-numpy](https://github.com/SFitz911/pandas-ta-numpy) | Teaching project for calculating and visualizing trading indicators with pandas, NumPy, and pandas-ta — not live trading |
| [Vibe Live Streaming](https://github.com/SFitz911/Vibe-Live-Streaming) | Browser-based live streaming for coding sessions, built with Next.js, Supabase, and LiveKit |
| [Lost at Sea](https://github.com/SFitz911/Lost_at_Sea) | Web app for maritime emergency response: weather, drift calculations, and interactive maps |
| [Resume Tracker](https://github.com/SFitz911/resume-tracker) | Tracks when a person opens a resume ([live demo](https://resume-tracker-sigma.vercel.app)) |
| [Avatar generator](https://github.com/SFitz911/sfitz911-avatar-generator) | Text-to-video avatar system using LongCat on Vast.ai |
| [NextSound Maya](https://github.com/SFitz911/NextSound_Maya_Project) | Music discovery app in React and TypeScript, using Spotify's API |
| [AI Event Manager](https://github.com/SFitz911/ai-event-manager) | Local Python event manager that turns a natural-language brief into structured events, QR codes, and check-ins |

---

## NextWork Learning Portfolio, proof of learning

Hands-on practice projects from [NextWork](https://nextwork.ai/). They are **proof of learning**, kept completely separate from the production work above: each one has its own repo, and none of them forks, imports, or depends on any other repo of mine.

<!-- NEXTWORK-LEARNING:START -->
[![Browse the NextWork Learning Portfolio](https://img.shields.io/badge/NextWork_Learning_Portfolio-Open_the_docs_site-1f6feb?style=for-the-badge&logo=github&logoColor=white)](https://sfitz911.github.io/nextwork-portfolio/)

**[Open the documentation site →](https://sfitz911.github.io/nextwork-portfolio/)** · Source index: [SFitz911/nextwork-portfolio](https://github.com/SFitz911/nextwork-portfolio) · [NextWork profile](https://nextwork.ai/portfolio/build_a_rag_api_with_fastapi_sfitz9111)


**131 projects** in **16 skill areas** · ✅ 55 completed · 🟡 19 partially completed · 📝 57 documented only

Each project lives in its own public repo (`nextwork-<slug>`), with an honest status. Partially completed means part of the guide was substituted or skipped (the repo says exactly what). Documented only means the guide needs an account, specific hardware, or personal data, so the repo holds a study plan and notes rather than a full build.

| Skill area | Projects | Examples |
|---|---|---|
| **AI Agents & MCP** | 4 · 2 completed, 1 partial, 1 documented | [Set Up Hermes Agent for Free](https://github.com/SFitz911/nextwork-set-up-hermes-agent-for-free) · [Create a Docker Container using Cursor](https://github.com/SFitz911/nextwork-create-a-docker-container-using-cursor) · [Give Hermes Agent Powers with MCP](https://github.com/SFitz911/nextwork-give-hermes-agent-powers-with-mcp) |
| **Claude Code** | 10 · 3 completed, 1 partial, 6 documented | [Claude Code Skills Basics](https://github.com/SFitz911/nextwork-claude-code-skills-basics) · [Set Up Claude Code's Status Line](https://github.com/SFitz911/nextwork-set-up-claude-codes-status-line) · [Improve AI Answers with /grill-me](https://github.com/SFitz911/nextwork-improve-ai-answers-with-grill-me) |
| **Claude for Work & Life** | 10 · 10 documented | [Automating Google Workspace with Claude](https://github.com/SFitz911/nextwork-automating-google-workspace-with-claude) · [Build a Workspace Agent with Claude](https://github.com/SFitz911/nextwork-build-a-workspace-agent-with-claude) · [Automate Your Email Briefing with Claude](https://github.com/SFitz911/nextwork-automate-your-email-briefing-with-claude) |
| **AI Solutions Engineering** | 13 · 5 completed, 1 partial, 7 documented | [First Steps in AI Solutions Engineering](https://github.com/SFitz911/nextwork-first-steps-in-ai-solutions-engineering) · [Engineer Reliable AI Solutions](https://github.com/SFitz911/nextwork-engineer-reliable-ai-solutions) · [Triage Incidents with LangGraph](https://github.com/SFitz911/nextwork-triage-incidents-with-langgraph) |
| **Local LLMs (Ollama)** | 2 · 2 completed | [Run Ollama On Your Own Machine](https://github.com/SFitz911/nextwork-run-ollama-on-your-own-machine) · [Build a RAG API with FastAPI](https://github.com/SFitz911/nextwork-build-a-rag-api-with-fastapi) |
| **Prompt Engineering** | 4 · 4 completed | [ChatGPT Prompting Hack](https://github.com/SFitz911/nextwork-chatgpt-prompting-hack) · [Prompt Engineering for Research](https://github.com/SFitz911/nextwork-prompt-engineering-for-research) · [Prompt Engineer a Lesson Plan](https://github.com/SFitz911/nextwork-prompt-engineer-a-lesson-plan) |
| **AI Security** | 4 · 3 completed, 1 partial | [Do this before downloading any MCP or Skill](https://github.com/SFitz911/nextwork-do-this-before-downloading-any-mcp-or-skill) · [Set Up Claude Code Guardrails](https://github.com/SFitz911/nextwork-set-up-claude-code-guardrails) · [AI Security Scanner for Python](https://github.com/SFitz911/nextwork-ai-security-scanner-for-python) |
| **Everyday AI (ChatGPT, Gemini, Grok, n8n)** | 15 · 15 documented | [Automate Your Calendar with AI](https://github.com/SFitz911/nextwork-automate-your-calendar-with-ai) · [Getting Started with ChatGPT](https://github.com/SFitz911/nextwork-getting-started-with-chatgpt) · [Automating daily tasks with ChatGPT](https://github.com/SFitz911/nextwork-automating-daily-tasks-with-chatgpt) |
| **Content Creation** | 8 · 1 completed, 7 documented | [Build a Blog Writing Crew with CrewAI](https://github.com/SFitz911/nextwork-build-a-blog-writing-crew-with-crewai) · [Automating Brand Marketing with Gemini](https://github.com/SFitz911/nextwork-automating-brand-marketing-with-gemini) · [Automating AI updates on X with Grok](https://github.com/SFitz911/nextwork-automating-ai-updates-on-x-with-grok) |
| **Design & Frontend** | 2 · 2 documented | [Ship a Landing Page with v0 and Vercel](https://github.com/SFitz911/nextwork-ship-a-landing-page-with-v0-and-vercel) · [Build a Spotify Clone with Cursor](https://github.com/SFitz911/nextwork-build-a-spotify-clone-with-cursor) |
| **Git & GitHub** | 4 · 4 completed | [Learn Git Fundamentals](https://github.com/SFitz911/nextwork-learn-git-fundamentals) · [Git Undo, Recovery, and Debugging](https://github.com/SFitz911/nextwork-git-undo-recovery-and-debugging) · [Git Branching and Rebasing](https://github.com/SFitz911/nextwork-git-branching-and-rebasing) |
| **System Design & Kubernetes** | 6 · 6 completed | [URL Shortener System Design](https://github.com/SFitz911/nextwork-url-shortener-system-design) · [Break a Distributed System on Purpose](https://github.com/SFitz911/nextwork-break-a-distributed-system-on-purpose) · [Launch a Kubernetes Cluster](https://github.com/SFitz911/nextwork-launch-a-kubernetes-cluster) |
| **Cloud & AWS Networking** | 10 · 10 completed | [Build a Virtual Private Cloud](https://github.com/SFitz911/nextwork-build-a-virtual-private-cloud) · [VPC Traffic Flow and Security](https://github.com/SFitz911/nextwork-vpc-traffic-flow-and-security) · [Creating a Private Subnet](https://github.com/SFitz911/nextwork-creating-a-private-subnet) |
| **Cloud & AWS Data & Serverless** | 8 · 6 completed, 2 partial | [Aurora Database with EC2](https://github.com/SFitz911/nextwork-aurora-database-with-ec2) · [Connect a Web App with Aurora](https://github.com/SFitz911/nextwork-connect-a-web-app-with-aurora) · [Load Data into DynamoDB](https://github.com/SFitz911/nextwork-load-data-into-dynamodb) |
| **AWS Chatbots (Amazon Lex)** | 6 · 6 completed | [Welcome to the Lex Chatbot series!](https://github.com/SFitz911/nextwork-welcome-to-the-lex-chatbot-series) · [Build a Chatbot with Amazon Lex](https://github.com/SFitz911/nextwork-build-a-chatbot-with-amazon-lex) · [Add Custom Slots to a Lex Chatbot](https://github.com/SFitz911/nextwork-add-custom-slots-to-a-lex-chatbot) |
| **Creative & Real-World AI Builds** | 25 · 3 completed, 13 partial, 9 documented | [Build a Rail-Crossing Safety Sandbox](https://github.com/SFitz911/nextwork-build-a-rail-crossing-safety-sandbox) · [Build a Vehicle Telemetry Decoder](https://github.com/SFitz911/nextwork-build-a-vehicle-telemetry-decoder) · [Build a Claude Code Game Mod](https://github.com/SFitz911/nextwork-build-a-claude-code-game-mod) |

The full catalog, write-ups, and verification notes are on the [portfolio site](https://sfitz911.github.io/nextwork-portfolio/).
<!-- NEXTWORK-LEARNING:END -->

---

## Tech

Tools I actually use in my repositories:

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

Also in active use across these repos: Ollama, LangChain, FAISS, Gradio, pandas, Alpaca, Supabase, and Vite.

---

## Community

I take part in the NextWork community and Build & Brew meetings in Houston — places for people who want to learn, build, and get practical experience with professional habits (repos, branches, pull requests, reviews, and documentation).

---

## Connect

- **GitHub:** [SFitz911](https://github.com/SFitz911)
- **Products:** [Redfish Radar](https://redfishradar.com) · [FitzWave Media](https://fitzwavemedia.com)
- **Learning portfolio:** [sfitz911.github.io/nextwork-portfolio](https://sfitz911.github.io/nextwork-portfolio/) · [NextWork profile](https://nextwork.ai/portfolio/build_a_rag_api_with_fastapi_sfitz9111)
- **Email:** [SFitz911@gmail.com](mailto:SFitz911@gmail.com)
- **Location:** Huffman, Texas, USA
- **Open to:** Collaboration, technical discussions, community projects, and opportunities to build useful software


---

> “Nothing is out of reach when you are willing to learn, solve one problem at a time, and keep building.”
