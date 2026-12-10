# Setup guide

This guide rebuilds the agent on your own machine. It assumes Docker Desktop and a Google AI Studio API key.

The Compose file pins the versions the flow was tested with: Flowise 3.1.2 and Qdrant 1.19.1. Other Flowise versions may change node settings or the export format.

## 1. Start Flowise and Qdrant

```bash
cp .env.example .env        # optional: change the port or data folders
docker compose up -d
```

- Flowise: http://localhost:3000
- Qdrant dashboard: http://localhost:6333/dashboard

Both containers keep their data in local folders (`./data/flowise`, `./data/qdrant`), which are excluded from Git.

## 2. Add your Gemini credential

In Flowise: **Credentials → Add Credential → Google Generative AI**, and paste your API key. The key stays in your Flowise instance; it is not part of the exported flow and must never be committed.

## 3. Build the Document Store

1. **Document Stores → Add New**, name it `plant-research-knowledge`.
2. **Add Document Loader → PDF File**, upload your protocol PDF (see [knowledge_base/](../knowledge_base/)), and use the **Recursive Character Text Splitter** with chunk size 1000 and overlap 100.
3. **Upsert config:**
   - Embeddings: Google Generative AI Embeddings, model `gemini-embedding-001`, task type `RETRIEVAL_DOCUMENT`
   - Vector store: Qdrant, URL `http://qdrant:6333` with the Compose file in this repository, collection `plant-research-knowledge`, dimension 3072, similarity Cosine
   - Record manager: SQLite (optional)
4. Click **Upsert**. The Qdrant dashboard should then show the collection with its points.

If Flowise runs in Docker but Qdrant runs separately on your computer, use `http://host.docker.internal:6333` instead. That is how the original project was set up.

## 4. Import the flow

1. **Agentflows → Add New → Load Agentflow**, and choose [flowise/plant-research-intelligence-agent.json](../flowise/plant-research-intelligence-agent.json).
2. Open the four model nodes (Condition Agent 0, Agent 0, Agent 1, Agent 2) and select your Gemini credential. The model name is set in **Custom Model Name**: `gemini-3.5-flash-lite`.
3. In Agent 0 and Agent 2, check that the Document Store `plant-research-knowledge` is selected.
4. **Save**. The test chat always runs the last saved version; an asterisk before the flow title means unsaved changes.

## 5. Point HTTP 0 at the experiment data

The exported flow already reads the experiment data from this repository:

`https://raw.githubusercontent.com/Ouad90/plant-research-intelligence-agent/main/mock_api/experiments.json`

No change is needed to try it. To use other data, point HTTP 0 at any URL that returns the same JSON structure, for example your own experiment-status API.

## 6. Run the tests

Work through [tests/test_cases.csv](../tests/test_cases.csv). Type only the question into the chat, clear the chat between tests (except T12), and expand **Process Flow** to check the route.
