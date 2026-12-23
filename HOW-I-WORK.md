# How I work

A full-stack engineer who orchestrates several AI models with MCP does more than build screens and databases, and more than type prompts into a chat. I work as an **agentic systems architect**: I design the bridge between AI models (such as Claude, Gemini and GPT) and the tools a company actually runs on (ERP, CRM, spreadsheets, databases, APIs), so that work done by people clicking and copying data becomes reliable, auditable and scalable software.

## Three pillars

- **Full-stack engineering (the foundation).** The interface people use, the business logic, the security and the database. This turns a loose automation into a product or SaaS that any employee or customer can operate without knowing what runs underneath.
- **Multi-AI orchestration (the distributed brain).** Instead of asking one model to do everything, the work is split across specialized agents. For example, a fast model triages an email or an invoice, a second one checks tax rules and a third drafts the reply or the code. The goal is to lower cost, latency and hallucinations.
- **Model Context Protocol, MCP (the universal plug).** Without a standard, each company system needs its own fragile connector. MCP standardizes that link: MCP servers expose databases, files, external APIs, repositories or legacy systems, and compatible agents discover what they can read and which actions they can run, within the permissions set for them.

## Built for production

Home-made automation breaks when an API changes or a model invents data. I design with guardrails, human approval for critical actions such as payments, audit logs and error handling.

## Illustrative scenario: from manual process to SaaS

A finance team receives 200 invoices a day as PDF files by email, types them into a system, checks them against the database and notifies a manager.

1. **Before (manual):** hours lost, typing errors and a bottleneck whenever someone is away.
2. **After (full-stack, multi-AI and MCP):** a simple web dashboard, with a workflow behind it. One agent reads the PDF, another validates the business tax registration number of a given country and checks the amounts against the ERP through an MCP server, and the system asks for one human approval click before releasing the payment. Everything is recorded, and the design can grow from 200 to 20,000 invoices without growing the manual workload at the same rate.
