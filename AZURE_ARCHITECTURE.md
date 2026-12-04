# Azure target architecture

## Agent responsibilities

1. **Monday Report Agent** — a scheduled Azure Functions timer (Monday by manager locale) loads the manager's approved profile and scope, retrieves current evidence, and creates an evidence-linked report. Deliver through Teams/Outlook/SharePoint only after manager identity and access checks.
2. **Conversational Chat Agent** — a Teams or web front end calls the chat service. Microsoft Foundry Agent Service hosts the agent; an approved toolbox exposes internal APIs and an MCP server for governed internet access. Each tool should be least-privilege, logged, and restricted by user identity and data policy.
3. **Meeting Assistant Agent** — a Teams app/bot handles meeting chat mentions and questions, calling the same knowledge retrieval service with a short-answer prompt. The Python endpoint in this POC is the Q&A backend.

## Azure service map

| Need | Suggested Azure service |
|---|---|
| Agent hosting, model/tool orchestration, MCP toolbox, tracing | Microsoft Foundry Agent Service |
| Retail documents, reports, approved profile data | Azure Data Lake Storage Gen2 / Blob Storage; retain trading facts in the retailer's governed warehouse (Fabric or Azure Databricks) |
| RAG, hybrid/vector retrieval, citations and metadata filters | Azure AI Search / Foundry IQ |
| LLM inference and Monday report fine-tuning | Microsoft Foundry model deployment (start with GPT-4.1-mini fine-tuning if available in the chosen region/quota) |
| Existing internal APIs and external MCP servers | Azure API Management in front of APIs; Foundry toolbox for governed MCP tools; outbound network allowlist |
| Competitor event ingestion from existing AWS SQS | Azure Container Apps Job or Function with a managed deployment identity where possible; poll SQS using AWS workload identity federation/short-lived credentials; forward to Azure Service Bus; idempotent consumer writes normalized events to the lake and search index |
| Scheduled Monday generation and event-driven indexing | Azure Functions (timer and Service Bus triggers) |
| API and Teams bot backend | Azure Container Apps or App Service |
| Teams interaction | Teams app + Azure Bot Service for meeting chat; Microsoft Graph for meeting/chat context with required tenant consent |
| Identity, secrets, network and monitoring | Microsoft Entra ID, managed identities, Key Vault, Private Link/VNet, Azure Monitor and Application Insights |

## Teams meeting boundary

The POC's `POST /meeting/ask` is the knowledge-answer backend. The practical first Teams deployment is a Teams bot added to the meeting that answers when mentioned in meeting chat. It does not capture or transcribe raw live audio. If the requirement is to hear speech and answer over live audio, Microsoft documents application-hosted real-time media bots as .NET/C# applications on Windows Server with substantial media infrastructure. Keep that media adapter as a separate service and call this Python Q&A API for grounded answers. For meetings where post-meeting/near-real-time transcript access is sufficient, use the Microsoft Graph transcript route and verify tenant policy/consent requirements.

## Fine-tuning recommendation

Use **GPT-4.1-mini supervised fine-tuning (SFT)** as the first candidate for report structure, prioritization, tone, and manager-specific writing conventions. Microsoft currently lists GPT-4.1-mini for fine-tuning; model availability, allowed regions, deployment types, quota, and lifecycle can change, so confirm them in the target Foundry project before committing. Keep changing sales, inventory, competitor prices, search terms, and each manager's access scope in retrieval/profile data. Fine-tuning is not a substitute for current evidence or authorization controls.

Build a sanitized training set from approved historical Monday reports: input = role/scope + structured evidence + reporting instructions; target = reviewed report with citations. Split by time and category for evaluation; remove personal/customer data; compare against the untuned baseline on citation correctness, factuality, coverage, usefulness, and latency. Do not train on raw chat history without data-owner approval and privacy review. Use one shared fine-tuned model with scoped profile prompts and retrieved evidence first; creating a separate model for every manager is operationally costly and can overfit.

## Security and production gaps to close

- The local POC has no authentication. Put it behind Entra ID and authorize each request using validated claims. Derive user and manager identity from tokens, never request JSON.
- Apply row/document-level access filters in Azure AI Search. Validate the user's category/region/brand entitlements before retrieval and again before calling API tools.
- Use managed identity for Azure services; do not store API keys or long-lived MCP tokens in source or app settings. Add tool allowlists, timeouts, rate limits, content filtering, and human approval for write actions.
- Add audit events, prompt/tool traces, quality evaluation, disaster recovery, data retention, and load/cost testing before production use.

## Local POC routes

- `GET /agents`
- `POST /monday-report` — `{"manager_id":"outdoor-merch-manager"}`
- `POST /chat` — `{"question":"...","user_id":"..."}`
- `POST /meeting/ask` — `{"question":"...","meeting_id":"..."}`
- `GET /health`

Set `AZURE_OPENAI_*` to enable generated text; otherwise the three agents use local evidence-grounded output. Set `MCP_SERVER_URL` to enable Streamable HTTP MCP tool discovery and calls from the conversational agent. In an Azure deployment, prefer Foundry's managed toolboxes and Entra-based identity over a static bearer token.
