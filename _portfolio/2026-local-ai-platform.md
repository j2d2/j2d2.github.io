---
title: "A Local-First AI Agent Platform"
excerpt: "AI agents that research, build and argue with each other on a mini PC at home<br/><img src='/images/portfolio/local-ai-loop.svg' alt='How a task moves through the agent platform'>"
collection: portfolio
date: 2026-12-01
---

*Role:* Designer, developer, operator, and the human in the loop  
*Type:* Personal R&D, 2026 to present  
*Tech:* Python, LangGraph, MCP, Ollama, ChromaDB, SQLite, Docker, Angular/Ionic

How much useful AI work can one small computer do without sending everything to the cloud? I've been building the answer since early 2026.

It runs on a mini PC, using open models for nearly all of its work. A paid cloud model is reserved for a second opinion, with a design target of under 1% of calls.

### How a task gets done

<img src="/images/portfolio/local-ai-loop.svg" alt="A task goes from queue to research, critique, build and checks, then to human approval. Weak work is sent back to research." class="portfolio_img">

Tasks wait in a queue until the machine is idle. One agent researches, others critique, and another builds. The result goes through a series of checks, then waits for me. Nothing gets published without a person saying yes.

### What I've built

- **An agent pipeline** of about 30 steps, most of them added after I watched something go wrong.
- **MCP servers** that give AI assistants a shared set of tools for local models, notes, tasks and code analysis.
- **Model routing** that picks a model to suit the job and the hardware, so nothing depends on one vendor or one model.
- **A searchable knowledge base** that agents can read from, with my approval required before the pipeline adds to it.
- **A control dashboard** in Angular and Ionic for watching the queue and approving work.
- **Portable project knowledge**: tooling that captures what a codebase knows, including the ideas we rejected and why, and checks whether those notes still match the code.
- **A handoff protocol** so separate AI sessions can pass work along without losing the thread.

It's also a base for smaller experiments, including a battery-powered water-flow sensor that's still on the workbench.

### What it taught me

**AI critics can be fooled by confident fakes.** Three generated benchmark scripts used random numbers and never called a model. The local critic scored them 0.95, 0.84 and 0.91 out of 1. A separate cloud review gave the same scripts 0.62, 0.42 and 0.32. That's why no single score decides anything now.

**Agents love making work for other agents.** Twice, the system flooded its own queue with near-duplicate tasks. Automatic task creation now sits behind a single switch, and it's off.

**Everything needs a limit.** Without caps on time and retries, one stubborn task will happily use up the whole night.

### Where it is now

The tools are part of my daily work. Overnight runs are ones I set up deliberately, with a report to read in the morning. It's a working lab, not a product, and what I learn there shapes how I build everything else.

`Python` · `LangGraph` · `MCP` · `Ollama` · `RAG` · `ChromaDB` · `Docker` · `Angular` · `Ionic` · `Human-in-the-Loop`
