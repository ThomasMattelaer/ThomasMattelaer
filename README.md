<!-- Header -->
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Thomas%20Mattelaer&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=Software%20Engineer%20%C2%B7%20Brussels&descSize=20&descAlignY=58&animation=fadeIn" alt="Thomas Mattelaer, Software Engineer in Brussels" />
</p>
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=2C5364&center=true&vCenter=true&width=620&lines=Software+engineer+%C2%B7+Brussels;Payment+%26+API+systems+in+production;Growing+into+AI+at+42+Brussels;RAG+pipelines+%C2%B7+Function+calling" alt="Software engineer, payment and API systems, growing into AI" />
</p>

## Hi, I'm Thomas 👋
 
**Software engineer in Brussels.** I spent three years on production back ends: a payment authorisation platform running at 99.9% uptime, REST and SOAP integrations, and ERP systems for enterprise clients. So I care less about the demo and more about what happens when code meets real users, real data and 3 a.m. incidents.
 
Right now I'm at **42 Brussels**, sharpening my fundamentals and moving towards AI engineering, one project at a time: a RAG pipeline, a function-calling agent, and whatever comes next.
 
I also started on the business side (Solvay, Louvain School of Management), which means I like talking to the people who have the problem before I write the code.
 
## 🧠 What I've built
 
### RAG Against the Machine
 
![Top language](https://img.shields.io/github/languages/top/ThomasMattelaer/42-rag-against-the-machine?style=flat-square&color=2c5364)
![Last commit](https://img.shields.io/github/last-commit/ThomasMattelaer/42-rag-against-the-machine?style=flat-square&color=2c5364)
 
**Problem:** LLMs answer confidently, even when they don't know your documents.<br>
**What I built:** a modular Retrieval-Augmented Generation pipeline that answers questions about the vLLM codebase, with each stage swappable: chunk → index → retrieve → augment → answer. Retrieval uses BM25, answers come from Qwen3-0.6B. Built to experiment with how each step changes answer quality.<br>
**Stack:** Python · BM25 · Qwen3-0.6B · Hugging Face Transformers · PyTorch · Pydantic · pytest<br>
👉 [Repo](https://github.com/ThomasMattelaer/42-rag-against-the-machine)
 
### Call Me Maybe: function calling with a small LLM
 
![Top language](https://img.shields.io/github/languages/top/ThomasMattelaer/42-call-me-maybe?style=flat-square&color=2c5364)
![Last commit](https://img.shields.io/github/last-commit/ThomasMattelaer/42-call-me-maybe?style=flat-square&color=2c5364)
 
**Problem:** a tool call is only useful if it's valid every time, not most of the time.<br>
**What I built:** a program that turns a natural-language request into a function call, using constrained decoding on a small model (Qwen3-0.6B). At every generation step, tokens that would break the JSON or the schema are masked out, so every output is valid by construction. The program writes the structure, the model picks the function and fills the values.<br>
**Stack:** Python · Qwen3-0.6B · constrained decoding (logit masking) · JSON schema<br>
👉 [Repo](https://github.com/ThomasMattelaer/42-call-me-maybe)
 
### Fly-in: drone route optimisation
 
![Top language](https://img.shields.io/github/languages/top/ThomasMattelaer/42-Fly-in?style=flat-square&color=2c5364)
![Last commit](https://img.shields.io/github/last-commit/ThomasMattelaer/42-Fly-in?style=flat-square&color=2c5364)
 
**Problem:** route several drones at once, efficiently, without them getting in each other's way.<br>
**What I built:** a Python route planner based on Dijkstra's algorithm, plus extra optimisation logic for the multi-drone case.<br>
**Stack:** Python · graph algorithms<br>
👉 [Repo](https://github.com/ThomasMattelaer/42-Fly-in)
 
<details>
<summary>More from 42 Brussels</summary>
- **Codexion**: multithreaded application in C, mutexes for safe access to shared resources. [Repo](https://github.com/ThomasMattelaer/42-codexion)
- **A-Maze-ing**: maze generation with DFS and shortest-path solving with BFS, in Python. [Repo] (https://github.com/ThomasMattelaer/42-A_maze_ing)
- **push_swap**: stack-sorting algorithm in C, optimised to use as few operations as possible. [Repo] (https://github.com/ThomasMattelaer/42-push_swap)
</details>

## 🔭 What I'm working on now
 
- Going deeper into software engineering at **42 Brussels** (peer-to-peer, project-based, no teachers, lots of C and Python).
- Learning AI engineering by building: evaluating retrieval quality in my RAG pipeline and adding new tools to the function-calling project.
- Looking for my next role as a **software engineer**, ideally in a team where I can grow into AI work. Brussels or remote.

## 🛠 Toolbox
 
<p align="center">
  <img src="https://skillicons.dev/icons?i=py,js,c,aws,pytorch,git,github,postman&perline=8" alt="Python, JavaScript, C, AWS, PyTorch, Git, GitHub, Postman" />
</p>
<p>
  <b>Languages:</b> Python, JavaScript, SQL, C<br>
  <b>Back end:</b> REST and SOAP APIs, system integrations, relational databases<br>
  <b>Cloud:</b> AWS (Certified Cloud Practitioner and Solutions Architect)<br>
  <b>Foundations:</b> data structures, graph algorithms (Dijkstra, BFS, DFS), multithreading<br>
  <b>AI (learning by building):</b> RAG pipelines, function calling, constrained decoding, Hugging Face Transformers<br>
  <b>Workflow:</b> Git, Postman, Jira, Agile, production support and incident response
</p>
 
## 📊 On GitHub
 
<p align="center">
  <img height="170" src="https://raw.githubusercontent.com/ThomasMattelaer/ThomasMattelaer/main/profile-summary-card-output/github_dark/3-stats.svg" alt="GitHub stats" />
  <img height="170" src="https://raw.githubusercontent.com/ThomasMattelaer/ThomasMattelaer/main/profile-summary-card-output/github_dark/2-most-commit-language.svg" alt="Most used languages" />
</p>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ThomasMattelaer/ThomasMattelaer/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/ThomasMattelaer/ThomasMattelaer/output/github-snake.svg" alt="Contribution snake" />
  </picture>
</p>

## 🌍 A bit more
 
- I speak French (native), English (professional) and some Dutch.
- I studied a semester in the US (Western Carolina University) and later handled US clients across time zones.
- Team sports player (football, padel) ⚽ 🎾 and a social butterfly 🦋

## 📫 Let's talk
 
If you're looking for a software engineer who has kept systems running in production and is now growing into AI, I'd love to hear from you.
 
- ✉️ [mattelaer.thomas@hotmail.com](mailto:mattelaer.thomas@hotmail.com)
- 💼 [LinkedIn](https://www.linkedin.com/in/Thomas-Mattelaer)
- 📍 Brussels, Belgium
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=110&section=footer" alt="" />
</p>
 
