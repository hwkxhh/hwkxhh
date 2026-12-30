# Hi, I'm Bishal Dahal

**AI Engineer | AI Security & Red Teaming (Prompt Injection)**

I build LLM applications, then test them the way an attacker would. My work covers RAG pipelines, vector databases, agents and tool use, and defences against prompt injection and jailbreaks.

I'm based in Nepal and hold a BSc (Hons) in Computing (Software Engineering) from the University of Northampton, with Second Class Upper honours. I'm open to remote AI Engineer and AI Security roles.

[Connect with me on LinkedIn](https://www.linkedin.com/in/dahal-bishal/)

## Featured projects

### [Enterprise MCP Tool Gateway](https://github.com/hwkxhh/-Enterprise-MCP-Tool-Gateway)

A gateway that stands between a team of AI agents and 18 company tools. It checks every call before it runs, and holds risky ones, such as refunds and password resets, until a person approves. A learning project in which all the data is invented.

- **Built with:** Python, the MCP Python SDK, Cedar policies, Starlette, and plain JavaScript and SVG for the live dashboard
- **Security:** deny by default, a token and tool list for each agent, a second check after approval, and a hash-chained audit log that shows if a line was edited
- **Tested with:** 55 automated tests, including an allowed and a denied case for every tool

### [Chat with your documents](https://github.com/hwkxhh/multi-agent-orchestrator)

Upload a document, ask questions about it, and open the exact passage behind each answer. If the document contradicts itself, the app shows both sides with their sources.

- **Built with:** Python, FastAPI, LangGraph, Qdrant and Claude
- **Search:** heading-aware chunking, local embeddings, hybrid search (vector and BM25) and reranking
- **Tested on a small set of invented documents:** 25 of 25 answers correct, and 10 of 10 prompt injection and related attacks blocked

## Other work

| Project | What it does |
|---|---|
| **Refinex** (final-year project) | Cleans messy spreadsheet data and explains it in plain language, using FastAPI, PostgreSQL, Celery, Redis, MinIO and React |
| **AI assistant for New Life Nepal** | Answers questions for a neurodevelopmental nonprofit from its own data, using Claude, RAG and a vector database |
| **LLM red teaming** | Attacked my own RAG chatbot with prompt injection and multi-turn jailbreaks, documented what worked, then hardened it |
| **Computer vision** | CNN-based vehicle detection, and hand-sign recognition trained on about 25,000 images |

## Skills

- **AI engineering:** RAG, embeddings, vector databases, LangChain, LangGraph, multi-agent orchestration, tool use, Model Context Protocol (MCP)
- **AI security:** agent access control, policy as code (Cedar), human approval, audit logging, direct and indirect prompt injection, jailbreaking, system prompt extraction, RAG poisoning, tool manipulation, input sanitization, system prompt hardening
- **Languages and backend:** Python, TypeScript, Node.js, React, FastAPI
- **Data and infrastructure:** PostgreSQL, Redis, Celery, MinIO, Docker, Git, CI/CD, pytest

## Experience

- **AI Developer & Application Security Tester, Mantrik Labs** (May 2026 to June 2026): worked on AI development for client websites and tools, and tested the team's sites for vulnerabilities before release.
- **Secretary & Volunteer Management, New Life Nepal** (2022 to April 2026): coordinated volunteers, handled confidential records and built the organization's AI assistant.

## Certifications

- Certified LLM Security Expert (CLLMSE), Red Team Leaders, 2026
- ISC2 Certified in Cybersecurity (CC), 2026
- AI Fluency for Nonprofits, Anthropic, 2026
- AI Fundamentals and Data Literacy, DataCamp, 2026
