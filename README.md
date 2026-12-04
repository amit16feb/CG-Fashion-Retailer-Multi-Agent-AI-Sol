# CG-Fashion-Retailer-Multi-Agent-AI-Sol
AI APP for a multi billion dollar fashion retailer.   3 AI agents - Monday report gen agent will look into Knowledge base, find key parameters and create reports specific to the an individual manager as per his scope of work.
# Fashion Retail Intelligence Assistant POC

This POC turns the supplied diagram into three Python agent flows: manager-specific Monday reporting, organization-wide Q&A with optional MCP tools, and Teams meeting knowledge Q&A. It includes sample fashion-retail data and an optional AWS SQS to Azure Service Bus bridge.

## Run locally

Requires Python 3.10 or newer. No packages or Azure credentials are needed for the local demonstration.

```powershell
python poc.py serve
```

The local API runs on `http://127.0.0.1:8000`:

```powershell
Invoke-RestMethod http://127.0.0.1:8000/agents
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/monday-report -ContentType 'application/json' -Body '{"manager_id":"outdoor-merch-manager"}'
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/chat -ContentType 'application/json' -Body '{"question":"What changed in competitor shell pricing?"}'
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/meeting/ask -ContentType 'application/json' -Body '{"question":"What are the top zero-result searches?","meeting_id":"demo"}'
```

The command-line demo remains available:

```powershell
python poc.py ask "What should I do about waterproof jackets?" --manager outdoor
python poc.py brief --manager outdoor
```

## Enable Azure OpenAI and MCP

Copy `.env.example` to `.env` and set the variables in your shell or hosting configuration. The sample code reads environment variables directly; it does not load `.env` automatically. Set `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_DEPLOYMENT`, and `AZURE_OPENAI_API_KEY` to enable generated answers. Set `MCP_SERVER_URL` to a Streamable HTTP MCP endpoint to let the conversational agent discover and call its published tools. That MCP service should expose only the approved internal API operations and internet search tools. For production, use Microsoft Entra ID/managed identity and Foundry-managed toolboxes instead of static secrets.

Without Azure credentials, all three agents return evidence-based local results. `data/manager_profiles.json` defines report scopes and parameters; `data/knowledge.json` is the sample knowledge base.

## Competitor feed bridge

The optional bridge is in `integrations/sqs_to_servicebus.py`. Install `requirements-azure.txt`, configure AWS SQS and Azure Service Bus environment variables, and run the bridge in a managed Azure job. Configure AWS workload identity federation for the job rather than long-lived AWS keys. The downstream consumer should deduplicate by `source_message_id` and index normalized events into Azure AI Search.

See [AZURE_ARCHITECTURE.md](AZURE_ARCHITECTURE.md) for the Azure service design, model recommendation, Teams meeting integration boundary, and production controls. The Python meeting route is the answer backend; actual Teams bot packaging and application-hosted live media capture require a separate Teams adapter.
