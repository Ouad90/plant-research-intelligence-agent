# Architecture

## Flow

```mermaid
flowchart LR
    U([Researcher question]) --> S[Start]
    S --> R{Condition Agent 0<br/>router}
    R -- "0: protocol / procedure" --> A0[Agent 0<br/>RAG on PRIA-SOP-001]
    A0 --> D0[Direct Reply 0]
    R -- "1: experiment status" --> H[HTTP 0<br/>GET experiment list]
    H --> CF[Custom Function 0<br/>response check]
    CF -- "DATA_OK / DATA_UNAVAILABLE" --> A1[Agent 1<br/>status reporter]
    A1 --> D2[Direct Reply 2]
    R -- "2: decision needed" --> A2[Agent 2<br/>protocol evidence]
    A2 --> HI{{Human Input 0<br/>reviewer}}
    HI -- Proceed --> D1[Direct Reply 1<br/>reviewer feedback]
    HI -- Reject --> D4[Direct Reply 4<br/>not approved]
    R -- "3: unclear / out of scope" --> D3[Direct Reply 3<br/>clarification]
    KB[(Qdrant<br/>plant-research-knowledge)] -.-> A0
    KB -.-> A2
```

## Components

| Node | Role | Key settings |
|---|---|---|
| Condition Agent 0 | Classifies the question into one of four routes. Never answers. | Temperature 0.1. Human review wins if a request also mentions a protocol or an experiment; clarification only if no other route clearly applies |
| Agent 0 | Answers protocol questions from the Document Store | Temperature 0.2. Cites `PRIA-SOP-001, Section …` only when the retrieved text answers the question |
| HTTP 0 | Fetches the experiment list | GET, no credentials. Reads [mock_api/experiments.json](../mock_api/experiments.json) from this repository (raw GitHub URL) |
| Custom Function 0 | Checks the API response before any model sees it | Returns `DATA_OK` + list, or `DATA_UNAVAILABLE: <reason>` if the response is not JSON or has no experiments list |
| Agent 1 | Reports the requested experiment's status | Temperature 0.2. Reports nothing when it receives `DATA_UNAVAILABLE`; says "could not be found" only for valid data without the ID |
| Agent 2 | Collects protocol evidence for a reviewer | Temperature 0.2. Explicitly told not to approve or reject |
| Human Input 0 | Reviewer chooses Proceed or Reject, with feedback | Fixed description; feedback enabled |
| Direct Reply 0–4 | Send the final message | Reply 3 and 4 are fixed texts |

All model nodes use Google Gemini `gemini-3.5-flash-lite` with conversation memory (window of the last 10 messages). The prompts are in [system-prompts.md](system-prompts.md).

## Knowledge base (RAG)

| Setting | Value |
|---|---|
| Source document | `Plant_Tissue_Sampling_Protocol_fixed.pdf` (synthetic SOP, document ID PRIA-SOP-001), PDF loader set to one document per page |
| Flowise Document Store | `plant-research-knowledge` |
| Text splitter | Recursive Character Text Splitter, chunk size 1,000 characters, overlap 100 |
| Result | 5 chunks (990, 956, 934, 998 and 278 characters), 4,156 characters in total |
| Embeddings | Google `gemini-embedding-001`, task type `RETRIEVAL_DOCUMENT` |
| Vector store | Qdrant 1.19.1, collection `plant-research-knowledge`, 3,072 dimensions, cosine similarity |
| Retrieval | Top K = 4 (Flowise default) |
| Record manager | SQLite, table `upsertion_records`, cleanup: none |

![Document Store configuration](../images/document-store-config.png)

![Text splitter settings and chunk preview](../images/text-splitter-config.png)

With only 5 chunks and Top K = 4, most questions retrieve almost the whole SOP. That makes retrieval easy to pass in testing and says little about how retrieval would behave with a larger document collection.

## Why four routes

- **Documents and live data are kept apart.** Experiment status changes; protocols do not. The status route never reads the SOP, and the protocol route never guesses a status.
- **Decisions stay with people.** Sample-integrity and deviation questions go to a reviewer. Agent 2 only gathers evidence.
- **The router checks for human review first.** A question like "according to the SOP, can we use these samples?" mentions a protocol, but it asks for a decision, so it goes to review (T13).
- **Unclear questions get a fixed reply.** Out-of-scope or vague questions do not reach a model that might try to answer them anyway (T15, T16).
- **API failures are checked in code, not only in the prompt.** Custom Function 0 labels the response before Agent 1 sees it, so an error page cannot be read as experiment data (T10, T14).

## Not implemented

Authentication and user roles, a record of who approved what in Human Input, secret management beyond Flowise credentials, logging and monitoring, and evaluation beyond the scripted tests. A production version for a real lab would need all of these, and the reviewer step in particular would need to record the reviewer's identity and decision.
