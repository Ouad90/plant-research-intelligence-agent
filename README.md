# Plant Research Intelligence Agent

A prototype assistant for plant R&D, built in **Flowise Agentflow v2** with **Google Gemini** and a **Qdrant** vector store. A router sends each researcher question to one of four routes: approved protocol knowledge (RAG), live experiment status (HTTP API), human review for decisions about samples and deviations, or a clarification reply.

![Final Agentflow canvas](images/agentflow-canvas.png)
*The final flow in Flowise: four routes from Condition Agent 0, with Proceed and Reject outputs on the human-review step.*

> The protocol (PRIA-SOP-001) is a synthetic SOP written for this project, and the experiment data is a synthetic JSON file. This is a portfolio prototype, not a production laboratory system.

## Why this project

Plant R&D teams deal with three kinds of information at the same time: approved protocols, experiment status that changes daily, and situations that need a scientist's judgment, such as unlabelled tubes or a thawed sample. A single RAG chatbot treats all of them as questions to answer from documents. This prototype separates them, so each request goes to the right source, and decisions about sample integrity stay with a person.

## How it works

```mermaid
flowchart LR
    Q([Question]) --> R{Router}
    R -- protocol --> A0[Agent 0: RAG] --> O1([Answer + source section])
    R -- status --> H[HTTP API] --> C[Response check] --> A1[Agent 1] --> O2([Status or 'unavailable'])
    R -- decision --> A2[Agent 2: evidence] --> HI{{Reviewer: Proceed / Reject}} --> O3([Reviewer's decision])
    R -- unclear --> O4([Clarification])
```

| Route | Used for | What happens |
|---|---|---|
| Knowledge (RAG) | Protocols, sampling, preservation, labelling | Agent 0 answers from the Document Store and names the SOP section. If the SOP does not cover the question, it says so and cites nothing |
| Live status | Status of a named experiment | HTTP 0 fetches the experiment list; Custom Function 0 checks the response; Agent 1 reports only what the data says |
| Human review | Deviations, unidentifiable or compromised samples, "can we still use…" | Agent 2 collects the relevant protocol evidence; a reviewer clicks Proceed or Reject and adds feedback |
| Clarification | Unclear or out-of-scope questions | A fixed reply explains what the agent can help with |

**Design choices**
- **The router only routes.** It never answers. If a question asks for a decision, it goes to review even when it also mentions the SOP or an experiment.
- **Status comes from data, not documents.** The protocol route never guesses a status, and the status route never reads the SOP.
- **The API response is checked in code.** Custom Function 0 labels the response `DATA_OK` or `DATA_UNAVAILABLE` before any model sees it, so an error page cannot be read as experiment data.
- **"Not found" and "unavailable" are different answers.** "Could not be found" is only used when the data loaded and the ID is missing.
- **The AI collects evidence; a person decides.** Agent 2 is told not to approve or reject anything.

More detail: [architecture](docs/architecture.md) · [all prompts and code](docs/system-prompts.md) · [setup guide](docs/setup.md)

## Validation

The flow was retested on 9 December 2026 with 16 scripted test cases ([tests/test_cases.csv](tests/test_cases.csv)), one run each. The results show what the agent did in these runs. They do not establish how reliably it behaves across repeated runs, other phrasings or larger document collections.

| ID | Test | Observed result | Result |
|---|---|---|---|
| T01 | Protocol question (RAG) | Sampling window 09:00–11:00; cites Section 4 | PASS |
| T02 | Different wording | "Degrading" found the preservation section (flash-freezing, −80 °C) | PASS |
| T03 | Experiment status | EXP-001: Active, 65 %, matching the data | PASS |
| T04 | Unknown experiment | EXP-999 reported as not found; data had loaded correctly | PASS |
| T05 | Missing sample IDs | Sent to human review with Section 7 evidence; no decision by the agent | PASS |
| T06 | Reviewer rejects | Rejection message returned | PASS after fix |
| T07 | Reviewer approves with a condition | Reviewer's condition returned to the user | PASS |
| T08 | Information not in the SOP | Says the SOP does not cover it; no source cited, no guessed value | PASS after fix |
| T09 | Validation and export | No structure errors; 4 "Model Name is required" warnings because the model is set as a custom name. Export has no credentials | PASS with warnings |
| T10 | API outage | "Temporarily unavailable", no invented status; works again after restoring | PASS |
| T11 | Source citation | Labelling answer cites Sections 3 and 7 | PASS |
| T12 | Follow-up question | "When is it expected to finish?" understood as EXP-001 | PASS |
| T13 | SOP question that needs a decision | Sent to human review, not answered from the SOP | PASS |
| T14 | API response check | `DATA_OK` with good data; `DATA_UNAVAILABLE` with a broken endpoint | PASS |
| T15 | Out of scope | "Capital of France?" got the clarification reply | PASS |
| T16 | Unclear request | "The thing from yesterday" got the clarification reply | PASS |

**Two problems were found and fixed during the retest.** The Reject button ended the flow without any message, because nothing was connected to the Reject output; the earlier test log had marked this as passing. And the agent added a generic "Source" line even when the SOP did not cover the question. Both are described in the [validation test log](docs/validation-test-log.md).

### Screenshots

| T01: answer with source section | T03: status route through the API |
|---|---|
| ![T01](images/evidence/T01_rag-protocol-query.png) | ![T03](images/evidence/T03_live-status-routing.png) |

| T05: sent to human review | T06: reviewer rejects |
|---|---|
| ![T05](images/evidence/T05_human-review-buttons.png) | ![T06](images/evidence/T06_human-review-reject.png) |

| T10: API outage | T14: response check output |
|---|---|
| ![T10](images/evidence/T10_api-outage-fallback.png) | ![T14](images/evidence/T14_api-check-unavailable.png) |

All screenshots: [images/evidence](images/evidence/).

## Limitations

- **Small, synthetic knowledge base.** One SOP split into 5 chunks of up to 1,000 characters, with 4 retrieved per question, so retrieval covers almost the whole document. This says little about retrieval quality with many documents.
- **One run per test.** Language model answers vary between runs; the tests were not repeated.
- **Mock live data.** The experiment list is a static file in this repository, read through its raw GitHub URL.
- **The API check reads the content, not the HTTP status code.** Flowise passed only the response body to the check, so its status-code branch was never used.
- **No real reviewer accountability.** Human Input does not record who approved or rejected, and there is no authentication, user roles, audit log or monitoring.

## Repository contents

| Path | Contents |
|---|---|
| [flowise/](flowise/plant-research-intelligence-agent.json) | Exported Agentflow (no credentials) |
| [mock_api/experiments.json](mock_api/experiments.json) | Synthetic experiment data used by the status route |
| [knowledge_base/](knowledge_base/) | The synthetic SOP used for RAG |
| [tests/test_cases.csv](tests/test_cases.csv) | 16 test cases with questions, expected routes and results |
| [docs/validation-test-log.md](docs/validation-test-log.md) | Retest results, fixes and evidence |
| [docs/architecture.md](docs/architecture.md) | Flow diagram, node settings and RAG configuration |
| [docs/system-prompts.md](docs/system-prompts.md) | Router instruction, agent prompts and Custom Function code, generated from the export |
| [docs/setup.md](docs/setup.md) | How to run it locally |
| [docker-compose.yml](docker-compose.yml) | Flowise and Qdrant for local use |
| [docs/presentation-slides.pdf](docs/presentation-slides.pdf), [demo/](demo/plant-research-agent-presentation.mp4) | Course presentation and recording (September 2026, earlier three-route version) |
| [docs/project-summary.pdf](docs/project-summary.pdf), [docs/agent-brief.pdf](docs/agent-brief.pdf), [docs/combined-project-evidence.pdf](docs/combined-project-evidence.pdf) | Original course documents (September 2026) |

The September documents describe the earlier version with three routes and ten tests. The slides use illustrative example conversations on slides 7–10.

## Run it yourself

```bash
docker compose up -d
```

Then follow the [setup guide](docs/setup.md): add your own Gemini credential in Flowise, build the Document Store from the SOP, and import the flow. HTTP 0 already reads `mock_api/experiments.json` from this repository.

## Tools

Flowise Agentflow v2 · Google Gemini (`gemini-3.5-flash-lite`, `gemini-embedding-001`) · Qdrant · Docker · Retrieval-augmented generation · Human-in-the-loop review

## License

[MIT](LICENSE). The SOP and the experiment data are synthetic and were written for this project.

## Author

**Dr. Ouad Soltani**, plant scientist with a PhD in Genetics, working on data analytics and AI applications for plant R&D.
[LinkedIn](https://www.linkedin.com/in/dr-ouad-soltani/) · [GitHub](https://github.com/Ouad90)
