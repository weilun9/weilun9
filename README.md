# Lawrance Tan Wei Lun

AI Engineer based in Johor Bahru, Malaysia. I build LLM applications that can be measured and trusted:
retrieval-augmented generation that cites its sources, and AI agents that automate routine work while
handing risky decisions to people.

Final-year Computer Science & IT student at Massey University (taught at PSB Academy Singapore), graduating
March 2027. Open to AI engineering internships from November 2026 and full-time roles from January 2027,
in Johor Bahru or Singapore.

## Featured projects

**[grounded-rag](https://github.com/weilun9/grounded-rag)**: document Q&A that answers only with cited sources, or refuses.
Hybrid retrieval (Chroma embeddings + BM25, fused with Reciprocal Rank Fusion and re-ranked by a cross-encoder)
inside a LangGraph pipeline with a citation check. On a 45-question benchmark with a local 9B model:
88.6% answer accuracy, 96.5% citation precision, 10/10 unanswerable questions refused.
FastAPI, Docker, GitHub Actions CI.

**[ar-collections-agent](https://github.com/weilun9/ar-collections-agent)**: an accounts-receivable follow-up agent
with its guardrails outside the model. It ranks overdue invoices by risk and sends reminders over WhatsApp and
Gmail with Slack alerts, using a rule engine that can only tighten decisions, pre-approved message templates only,
a 48-hour window for a person to take over, and an LLM limited to summaries that are rejected if they contain
numbers not in the records. Built on simulated data, dry-run by default; 63 tests.

**[autonomous-coding-agent](https://github.com/weilun9/autonomous-coding-agent)**: a Claude Agent SDK loop from
requirements to a reviewed git commit, with a tool allow-list and human approval before any push or publish.

## Tools I use

Python · FastAPI · LangGraph · LangChain · Chroma · sentence-transformers · Ollama · Claude / OpenAI APIs ·
Docker · GitHub Actions · AWS (Lambda, DynamoDB, IoT Core, CloudFormation) · SQL · TypeScript / Next.js

## Languages

English · Mandarin · Malay
