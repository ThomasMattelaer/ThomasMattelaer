<!-- Header -->
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Thomas%20Mattelaer&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=AI%20Engineer%20%C2%B7%20Brussels&descSize=20&descAlignY=58&animation=fadeIn" alt="Thomas Mattelaer, AI Engineer in Brussels" />
</p>
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=2C5364&center=true&vCenter=true&width=620&lines=RAG+pipelines+%C2%B7+Tool-calling+agents;Constrained+decoding+on+small+LLMs;Built+on+production+back-end+experience" alt="RAG pipelines, tool-calling agents, constrained decoding" />
</p>
## Hi, I'm Thomas 👋
 
**AI engineer in Brussels.** I build LLM systems that have to work in the real world: retrieval pipelines, agents that call functions reliably, and the boring-but-critical plumbing around them.
 
Before AI, I spent three years on production back ends: a payment authorisation platform running at 99.9% uptime, REST and SOAP integrations, and ERP systems for enterprise clients. So I care less about the demo and more about what happens when it meets real users, real data and 3 a.m. incidents.
 
I also started on the business side (Solvay, Louvain School of Management), which means I like talking to the people who have the problem before I write the code.
 
## 🧠 What I've built
 
<p align="center">
  <a href="https://github.com/ThomasMattelaer/42-rag-against-the-machine"><img src="https://github-readme-stats.vercel.app/api/pin/?username=ThomasMattelaer&repo=42-rag-against-the-machine&theme=transparent&hide_border=true" alt="RAG Against the Machine" /></a>
  <a href="https://github.com/ThomasMattelaer/42-call-me-maybe"><img src="https://github-readme-stats.vercel.app/api/pin/?username=ThomasMattelaer&repo=42-call-me-maybe&theme=transparent&hide_border=true" alt="Call Me Maybe" /></a>
</p>
### RAG Against the Machine
**Problem:** LLMs answer confidently, even when they don't know your documents.
**What I built:** a modular Retrieval-Augmented Generation pipeline that answers questions about the vLLM codebase, with each stage swappable: chunk → index → retrieve → augment → answer. Retrieval uses BM25, answers come from Qwen3-0.6B. Built to experiment with how each step changes answer quality.
**Stack:** Python · BM25 · Qwen3-0.6B · Hugging Face Transformers · PyTorch · Pydantic · pytest
👉 [Repo](https://github.com/ThomasMattelaer/42-rag-against-the-machine)
 
### Call Me Maybe: function-calling agent
**Problem:** an agent is only useful if its tool calls are valid every time, not most of the time.
**What I built:** an AI agent that turns a natural-language request into a function call, using constrained decoding on a small model (Qwen3-0.6B). At every generation step, tokens that would break the JSON or the schema are masked out, so every output is valid by construction. The program writes the structure, the model picks the function and fills the values.
**Stack:** Python · Qwen3-0.6B · constrained decoding (logit masking) · JSON schema
👉 [Repo](https://github.com/ThomasMattelaer/42-call-me-maybe)
 
### Fly-in: drone route optimisation
**Problem:** route several drones at once, efficiently, without them getting in each other's way.
**What I built:** a Python route planner based on Dijkstra's algorithm, plus extra optimisation logic for the multi-drone case.
**Stack:** Python · graph algorithms
👉 [Repo](https://github.com/ThomasMattelaer/42-Fly-in)
 
<details>
<summary>More from 42 Brussels</summary>
- **Codexion**: multithreaded application in C, mutexes for safe access to shared resources. [Repo](https://github.com/ThomasMattelaer/42-codexion)
- **A-Maze-ing**: maze generation with DFS and shortest-path solving with BFS, in Python. [Repo](https://github.com/ThomasMattelaer/42-A_maze_ing)
- **push_swap**: stack-sorting algorithm in C, optimised to use as few operations as possible. [Repo](https://github.com/ThomasMattelaer/42-push_swap)
</details>
## 🔭 What I'm working on now
 
- Going deeper into software engineering at **42 Brussels** (peer-to-peer, project-based, no teachers, lots of C and Python).
- Pushing my RAG and agent projects further: evaluating retrieval quality and adding new tools to the agent.
- Looking for my next role as an **AI engineer** in Brussels or remote.
## 🛠 Toolbox
 
<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,js,c,aws,git,github,postman&perline=8" alt="Python, PyTorch, JavaScript, C, AWS, Git, GitHub, Postman" />
</p>
**AI / LLM:** RAG pipelines, function calling, constrained decoding, AI agents, Hugging Face Transformers
**Languages:** Python, JavaScript, SQL, C
**Back end:** REST and SOAP APIs, system integrations, relational databases
**Cloud:** AWS (Certified Cloud Practitioner and Solutions Architect)
**Foundations:** data structures, graph algorithms (Dijkstra, BFS, DFS), multithreading
**Workflow:** Git, Postman, Jira, Agile, production support and incident response
 
## 📊 On GitHub
 
<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=ThomasMattelaer&show_icons=true&theme=transparent&hide_border=true&count_private=true" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ThomasMattelaer&layout=compact&theme=transparent&hide_border=true" alt="Top languages" />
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
 
If you're building something with LLMs and need someone who can also keep it running in production, I'd love to hear about it.
 
- ✉️ [mattelaer.thomas@hotmail.com](mailto:mattelaer.thomas@hotmail.com)
- 💼 [LinkedIn](https://www.linkedin.com/in/Thomas-Mattelaer)
- 📍 Brussels, Belgium
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=110&section=footer" alt="" />
</p>
 
