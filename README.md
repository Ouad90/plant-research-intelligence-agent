# Plant Research Intelligence Agent

A prototype agentic RAG assistant for plant R&D, built in **Flowise Agentflow v2** with **Google Gemini** and a **Qdrant**-backed Document Store. A router agent sends each researcher question to one of three paths: approved protocol knowledge (RAG), live experiment status (HTTP API), or human review for sensitive decisions.

![Final Agentflow canvas](images/agentflow-canvas.png)
*The final three-path Agentflow in Flowise.*

> The knowledge source is a synthetic SOP written for this project (PRIA-SOP-001), and the experiment-status endpoint returns mock data. This is a portfolio prototype, not a production laboratory system.

## Why this project

Plant R&D teams work with three kinds of information at once: approved protocols, experiment status that changes over time, and situations that need a scientist's judgment. A single RAG chatbot treats them all as questions to answer from documents. This prototype separates them, so that each kind of request goes to the right source, and decisions about protocol deviations or sample integrity stay with a person.

## How it works

```
User question → Condition Agent 0 → ┬ Agent 0 (RAG: plant-research-knowledge) → Direct Reply
                                    ├ HTTP 0 (experiment API) → Agent 1 (status) → Direct Reply
                                    └ Agent 2 (protocol evidence) → Human Input 0 (Proceed / Reject) → Direct Reply
```

| Path | When it is used | What happens |
|---|---|---|
| Knowledge (RAG) | Protocols, sample collection, handling, preservation, data-management guidance | Agent 0 retrieves from the Document Store and answers only from the retrieved text |
| Live status | Current status or progress of a named experiment | HTTP 0 calls the experiment API; Agent 1 reports only what the API returned |
| Human review | Protocol deviations, sample-integrity or traceability problems, approval requests | Agent 2 summarises the relevant protocol evidence; a human reviewer decides Proceed or Reject |

**Design choices**
- **The router only routes.** Condition Agent 0 classifies intent and never answers, so each downstream agent has one job.
- **Dynamic data does not come from documents.** Experiment status is fetched from the API, not inferred from static text or model memory.
- **The AI supplies evidence; the human decides.** Agent 2 is explicitly told not to approve or reject anything.
- **"Not found" and "unavailable" are different answers.** Agent 1 says an experiment ID could not be found only when the API returned valid data without that ID. If the API fails, it says the live data is temporarily unavailable.

The full prompts are in [docs/system-prompts.md](docs/system-prompts.md).

## Validation

Ten documented tests were run against the final flow. The results describe the behaviour observed in these tests. They do not establish how reliably the agent behaves with other users, phrasings or documents.

| ID | Test | Observed result | Result |
|---|---|---|---|
| T01 | Internal protocol (RAG) | Answer grounded in PRIA-SOP-001, including the Arabidopsis sampling window | PASS |
| T02 | Semantic retrieval | Preservation guidance (flash-freezing, −80 °C storage) found despite different wording | PASS |
| T03 | Live status request | Routed through HTTP 0 to Agent 1; status returned for the requested experiment | PASS |
| T04 | Unknown experiment ID | Reported as not found; no status invented | PASS |
| T05 | Protocol deviation | Missing-sample-ID case routed to Agent 2 and Human Input 0 | PASS |
| T06 | Human review: Reject | Reject path ran and returned a non-approval response | PASS |
| T07 | Human review: Proceed | Proceed path ran and returned the reviewer's feedback | PASS |
| T08 | Unsupported information | Stated that the protocol does not specify the requested concentration | PASS |
| T09 | Flow validation and export | No structural issues; flow exported as JSON | PASS |
| T10 | Live API outage | Invalid endpoint gave "temporarily unavailable", with no invented status; after restoring it, EXP-001 returned Active, 65% | PASS |

### Screenshots

| T01: RAG answer from PRIA-SOP-001 | T03: routing through HTTP 0 |
|---|---|
| ![T01](images/evidence/T01_rag-protocol-query.png) | ![T03](images/evidence/T03_live-status-routing.png) |

| T04: unknown ID | T10: API outage | T10: after restoring the endpoint |
|---|---|---|
| ![T04](images/evidence/T04_unknown-experiment-id.png) | ![T10](images/evidence/T10_api-outage-fallback.png) | ![T10 regression](images/evidence/T10_regression-after-restore.png) |

More screenshots are in [images/evidence](images/evidence/) and in the full [validation test log](docs/validation-test-log.pdf). The test log does not include screenshots of the Proceed and Reject decisions themselves (T05–T07).

The slides use illustrative example conversations on slides 7–10; the screenshots above are from the actual tests.

## Limitations

- The knowledge base is one synthetic SOP, and the experiment API returns mock data.
- Ten scripted tests are not a broad evaluation. More test cases, phrasings and real users are needed before drawing conclusions about reliability.
- Authentication, role-based access, secret management, audit logging and monitoring are not implemented.
- A minor duplication in the Human Input evidence display was seen during development.
- Chunk size, overlap and the embedding model are set in the Flowise Document Store and are not part of the exported flow.

The [combined project evidence](docs/combined-project-evidence.pdf) includes a readiness audit of what a production version would need.

## Repository contents

| Path | Contents |
|---|---|
| [flowise/plant-research-intelligence-agent.json](flowise/plant-research-intelligence-agent.json) | Exported Agentflow (no credentials included) |
| [docs/system-prompts.md](docs/system-prompts.md) | Router instruction and all agent prompts, copied from the export |
| [docs/project-summary.pdf](docs/project-summary.pdf) | Written project summary |
| [docs/agent-brief.pdf](docs/agent-brief.pdf) | One-page agent brief |
| [docs/validation-test-log.pdf](docs/validation-test-log.pdf) | Ten-test validation log with screenshots |
| [docs/combined-project-evidence.pdf](docs/combined-project-evidence.pdf) | Prompts, RAG configuration, results, platform comparison and readiness audit |
| [docs/presentation-slides.pdf](docs/presentation-slides.pdf) | Final presentation slides |
| [demo/plant-research-agent-presentation.mp4](demo/plant-research-agent-presentation.mp4) | Recorded presentation (10 min) |
| [images/](images/) | Canvas, HTTP node configuration and test screenshots |

## Running it yourself

1. Import the JSON in Flowise: **Agentflows → Add New → Load Agentflow**.
2. Add your own Google Gemini credential to the four model nodes.
3. Create a Document Store named `plant-research-knowledge` backed by Qdrant, load your protocol documents, and select it in Agent 0 and Agent 2.
4. HTTP 0 points to a public mock endpoint. Replace it with your own experiment-status API if you have one.

## Tools

Flowise Agentflow v2 · Google Gemini (`gemini-3.1-flash-lite-preview`) · Qdrant · Retrieval-augmented generation · HTTP API · Human-in-the-loop

## Author

**Dr. Ouad Soltani**, plant scientist with a PhD in Genetics, working on data analytics and AI applications for plant R&D.
[LinkedIn](https://www.linkedin.com/in/dr-ouad-soltani/) · [GitHub](https://github.com/Ouad90)
