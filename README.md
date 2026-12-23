# Hi, I'm Babak

I'm an AI Solutions Architect and Senior Software Engineer with 20+ years of
end-to-end software delivery. I design and build AI agents, copilots and
question answering over company documents, with checks in code around the model.
Most of my client work is in .NET and Azure. I also build in Python, TypeScript,
React and AWS.

## How I build AI features

- **Code owns the facts.** Prices, availability, schedules and financial
  figures are computed by code. The model explains; it does not decide.
- **Model text is checked before anyone acts on it.** A deterministic validator
  reads the draft. A refused draft gets one rewrite, then a fixed fallback.
- **Answers are grounded.** Retrieval supplies the passages, the answer cites
  them, and retrieved text is treated as untrusted data.
- **Actions are governed.** Tools are typed and limited, changes are audited,
  and a person approves anything that changes business data.
- **Coding agents work behind gates.** An agent writes the code, checks in code
  look at scope, risk and price changes, and a person decides the merge.
- **Status is stated honestly.** I describe a feature at the level it was
  actually validated: live, demo, or tested locally.

## Public repositories

| Repository | What it shows |
|---|---|
| [policypilot](https://github.com/Babak73314/policypilot) | **AI agents in Python and TypeScript.** An insurance copilot for a fictional agency: LangGraph agents on Claude, cited policy answers, prices computed by code and human approval. Includes an MCP server, n8n workflows, 240+ tests and a 40-scenario eval suite that also ran against Claude through the live API. **New: an [agent factory](https://github.com/Babak73314/policypilot/tree/main/factory)** with four Claude Code subagents (spec writer, builder, verifier, approver) and gates that catch a silent price change even when the unit tests pass. The gates are tested; the first full agent run is next. Runs locally with Docker and no API key. |
| [grounded-hotel-concierge](https://github.com/Babak73314/grounded-hotel-concierge) | **AI guardrails in .NET.** A hotel concierge where code computes every price and model text must pass a deterministic gate. 422 tests, no cloud account needed. The drafts are scripted; no model is connected. A slice of my own platform. |
| [grounded-help-center](https://github.com/Babak73314/grounded-help-center) | **RAG in TypeScript.** A bilingual Next.js help center whose assistant answers only from its own articles: hybrid retrieval in PostgreSQL (pgvector), a code-level answer check and an AWS CDK stack. Runs locally with no cloud account. |
| [ai-platform-architecture](https://github.com/Babak73314/ai-platform-architecture) | **Architecture, no code.** The design of my own enterprise AI platform: layers, dependency rules, AI orchestration, security and delivery status. |

Most of my other work is private. Client code belongs to the client, and my own
platform is a commercial product.

## Selected work

**My own enterprise AI platform (2025–present).** A modular .NET 10 platform
that I designed, built and tested independently. One shared AI core serves a
live bilingual sales website with text and voice, a public hotel concierge demo,
and locally validated healthcare, real-estate, commerce and finance
applications. Details are in the architecture repository above.

**AI code-review platform, for an Australian software company.** I architected
and developed an advisory review platform on Azure that combined deterministic
structural analysis with Azure OpenAI review of GitHub pull requests. The work
included an event-driven .NET backend, a React and TypeScript dashboard, and
organisation-level access controls. Findings were advisory and never blocked a
merge.

**Logistics copilot on Microsoft Fabric, for a United States enterprise
client.** I moved logistics ETL to Fabric Dataflow Gen2 and a Lakehouse on Delta
tables, built PySpark transformations and Power BI models for shipment KPIs, and
designed two answer paths: structured data for KPI questions, document search
for contract questions.

**AI deliverables copilot, for an Australian enterprise client.** I led the .NET
backend for AI-generated communication plans, stakeholder matrices and training
plans, with document ingestion on Azure Functions, filtered retrieval on Azure
AI Search, and validation so that a malformed model answer never reached a
document.

**Guided assessments and forms assistant, for a public-sector health
organisation in Ireland.** I developed a Blazor and .NET platform for guided
assessments, form completion and summaries using Azure OpenAI, Azure AI Search
and Azure SQL, with PDF-based form generation and audit history.

**Bilingual web platform with a grounded Q&A assistant on AWS.** I built a
React, Next.js and TypeScript site whose assistant answers only from published
content: hybrid retrieval in Aurora PostgreSQL with pgvector, Titan embeddings
on Amazon Bedrock, Claude through the Anthropic API, a code-level check on every
answer, and infrastructure defined in AWS CDK. The site is live. A public sample
of the same architecture is in grounded-help-center.

**Earlier work.** A sales and test-drive system for an automotive brand in
Türkiye (Azure, .NET, Blazor) that went into production use, insurance CRM and
policy automation, and ERP delivery covering finance, payroll, warehouse and
sales.

## Technologies

- **Languages and frameworks:** C#, .NET 8/9/10, ASP.NET Core, Blazor, EF Core,
  TypeScript, React, Next.js, Python, FastAPI
- **AI and retrieval:** Azure OpenAI, Microsoft Foundry, Anthropic Claude,
  Google Gemini, Microsoft Agent Framework, LangChain and LangGraph, MCP
  servers, RAG with hybrid search, structured output, tool calling, live voice
  over WebRTC
- **Agent engineering:** Claude Code, Codex, MCP servers, LangGraph, n8n, evals
  in CI, human approval, guardrails in code
- **Azure:** Functions, App Service, Service Bus, Azure SQL, AI Search, Document
  Intelligence, Key Vault, Application Insights
- **AWS:** CDK, Lambda, Aurora PostgreSQL, Amazon Bedrock, S3, CloudFront
- **Data:** SQL Server, PostgreSQL with pgvector, Microsoft Fabric, PySpark,
  Power BI
- **Practice:** architecture and solution design, infrastructure as code, CI/CD
  with GitHub Actions and Azure DevOps, automated testing

## How I work

I code hands-on and work with Claude Code and Codex. I set the architecture, the
scope and the acceptance criteria. Claude Code does much of the implementation,
Codex reviews it in a separate session, and I make the final decision and stay
responsible for the result.

I work remotely and am available for full-time, contract or project work.
