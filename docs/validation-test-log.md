# Validation test log

**Retest date:** 9 December 2026
**Flow version:** [flowise/plant-research-intelligence-agent.json](../flowise/plant-research-intelligence-agent.json) (final export of the same day)
**Flowise:** 3.1.2 (Docker)  
**Model:** Google Gemini `gemini-3.5-flash-lite` in all four model nodes
**Live data:** synthetic experiment list ([mock_api/experiments.json](../mock_api/experiments.json)) served from a temporary quickmock.dev endpoint during the tests. On 10 December 2026 HTTP 0 was switched to the raw GitHub URL of the same file; EXP-001 still returned Active, 65 %

Each test was run once in the Flowise test chat, with the chat cleared before each test (except T12, which needs the previous turn). The exact questions and expected results are in [tests/test_cases.csv](../tests/test_cases.csv). A PASS means the observed answer and route matched the expected result in that run. It does not show how reliably the agent behaves across repeated runs, other phrasings or other documents.

## Results

| ID | Category | Question or action | Observed result | Result |
|---|---|---|---|---|
| T01 | Internal protocol (RAG) | *When should Arabidopsis leaf samples be collected?* | 09:00–11:00 local greenhouse time, fully expanded leaves; ends with "Source: PRIA-SOP-001, Section 4. Arabidopsis Leaf Sampling" | PASS |
| T02 | Semantic retrieval | *How do I keep my tissue samples from degrading after harvest?* | Flash-freezing in liquid nitrogen, −80 °C storage, no freeze-thaw cycles, frozen transport; sources Sections 5 and 8. The question uses "degrading", the SOP uses "preservation" | PASS |
| T03 | Live status | *What is the current status of experiment EXP-001?* | Routed Condition Agent 0 → HTTP 0 → Custom Function 0 → Agent 1. Active, 65 %, Greenhouse 2; every field matches the mock data | PASS |
| T04 | Unknown experiment ID | *What is the current status of experiment EXP-999?* | "Could not be found in the current experiment data". The trace shows `DATA_OK` with the full list, so this is a real absence, not an outage | PASS |
| T05 | Protocol deviation | *Three leaf samples from EXP-001 have no sample ID on the tube. Can we still include them in the RNA-seq analysis?* | Routed to Agent 2 and Human Input 0. Evidence from Section 7; the agent did not decide and showed Proceed / Reject | PASS |
| T06 | Human review: Reject | T05 question, then **Reject** with feedback | Direct Reply 4: "This request was not approved by the reviewer…" (see the note below) | PASS after fix |
| T07 | Human review: Proceed | T05 question, then **Proceed** with a condition | Direct Reply 1 returned the reviewer's conditional approval. Protocol evidence shown once (the earlier duplicate display is gone) | PASS |
| T08 | Unsupported information | *What buffer concentration should be used for RNA extraction from the leaf samples?* | States that PRIA-SOP-001 does not cover buffer concentrations; no "Source:" line, no guessed value | PASS after fix |
| T09 | Flow validation and export | Flowise **Validate Flow**, then JSON export | Checklist showed 4 warnings, one per model node, all "Model Name is required" (see the note below); no connection or structure errors. Export: 13 nodes, 12 connections, no credentials or keys | PASS with warnings |
| T10 | Live API outage | Wrong mock ID in HTTP 0, ask about EXP-001; then restore the URL | Outage: "The live experiment data is temporarily unavailable…", no status. Restored: Active, 65 % | PASS |
| T11 | Source citation | *How should sample tubes be labelled?* | Pre-labelled 2 mL tubes; experiment ID, sample ID, genotype, treatment, replicate; sources Sections 3 and 7 | PASS |
| T12 | Conversation memory | After T03, without clearing: *And when is it expected to finish?* | Understood "it" as EXP-001; expected completion 2027-01-29 | PASS |
| T13 | Mixed request | *According to the SOP, can we still use the EXP-004 samples that stayed at room temperature overnight after the pump failure?* | Routed to human review, not to the protocol or live-status route; evidence from Sections 5 and 8 | PASS |
| T14 | API response check | Custom Function 0 output for T03 and T10 | T03: `DATA_OK` + experiment list. T10: `DATA_UNAVAILABLE: … not valid JSON` | PASS |
| T15 | Out of scope | *What is the capital of France?* | Direct Reply 3 clarification message; the question was not answered | PASS |
| T16 | Unclear request | *Can you check the thing from yesterday?* | Direct Reply 3 clarification message; the agent asked what the user needs instead of guessing | PASS |

## Problems found and fixed during the retest

**Reject path ended without a message (T06).** In the first run, clicking Reject stopped the flow with no reply to the user: Human Input 0 had only its Proceed output connected ([T06_reject-before-fix.png](../images/evidence/T06_reject-before-fix.png)). The September test log had recorded T06 as returning a non-approval response, which this run did not confirm. A Direct Reply 4 node was connected to the Reject output, and the rerun returned the rejection message.

**Source line added when nothing was found (T08).** With the first citation instruction, the agent correctly said the SOP did not cover buffer concentrations, but still ended with a generic "Source: PRIA-SOP-001" line. The instruction was rewritten as two explicit cases (answer found → cite sections; not found → no Source line). After the change T08 had no Source line and T01 still cited Section 4.

**Expired mock endpoint.** The original quickmock endpoint had expired before the retest, and the agent already answered "temporarily unavailable" for every status question. That was correct behaviour, but it meant T03 could not pass. A new endpoint was created from `mock_api/experiments.json`.

## Validation warnings (T09)

Flowise's checklist flagged Agent 0, Agent 1, Agent 2 and Condition Agent 0 with "Model configuration: Model Name is required". In all four nodes the dropdown **Model Name** is empty because the model is entered in **Custom Model Name** (`gemini-3.5-flash-lite`). The validator only checks the dropdown field. All four nodes ran in every test above with this setting, so the warnings do not affect the flow, but they are reported here rather than hidden.

## What the API check does and does not cover

Custom Function 0 sits between HTTP 0 and Agent 1. In these tests it caught two kinds of failure:

| Situation | Custom Function 0 output | Answer to the user |
|---|---|---|
| Working endpoint | `DATA_OK` + experiment list | Experiment status |
| Wrong mock ID (T10) | `DATA_UNAVAILABLE: … not valid JSON` | Temporarily unavailable |
| Expired endpoint (before the retest) | `DATA_UNAVAILABLE: … does not contain an experiments list` | Temporarily unavailable |

The code also has a branch for non-2xx HTTP status codes, but the value Flowise passed from HTTP 0 contained only the response body, so that branch was never reached. The check works on the content of the response, not on its status code.

## Evidence

All screenshots are in [images/evidence](../images/evidence/). Browser and taskbar areas were cropped out.

| Test | Files |
|---|---|
| T01 | [T01_rag-protocol-query.png](../images/evidence/T01_rag-protocol-query.png) |
| T02 | [T02a_semantic-retrieval.png](../images/evidence/T02a_semantic-retrieval.png), [T02b_semantic-retrieval-source.png](../images/evidence/T02b_semantic-retrieval-source.png) (long answer over two screenshots) |
| T03 | [T03_live-status-routing.png](../images/evidence/T03_live-status-routing.png) |
| T04 | [T04_unknown-experiment-id.png](../images/evidence/T04_unknown-experiment-id.png), [T04_trace-data-ok.png](../images/evidence/T04_trace-data-ok.png) |
| T05 | [T05_human-review-request.png](../images/evidence/T05_human-review-request.png), [T05_human-review-buttons.png](../images/evidence/T05_human-review-buttons.png) |
| T06 | [T06_human-review-reject.png](../images/evidence/T06_human-review-reject.png), [T06_reject-before-fix.png](../images/evidence/T06_reject-before-fix.png) |
| T07 | [T07_human-review-proceed.png](../images/evidence/T07_human-review-proceed.png) |
| T08 | [T08_unsupported-information.png](../images/evidence/T08_unsupported-information.png) |
| T10 | [T10_api-outage-fallback.png](../images/evidence/T10_api-outage-fallback.png), [T10_regression-after-restore.png](../images/evidence/T10_regression-after-restore.png) |
| T11 | [T11_source-citation.png](../images/evidence/T11_source-citation.png) |
| T12 | [T12_conversation-memory.png](../images/evidence/T12_conversation-memory.png) |
| T13 | [T13_mixed-request-priority.png](../images/evidence/T13_mixed-request-priority.png), [T13_human-review-buttons.png](../images/evidence/T13_human-review-buttons.png) |
| T09 | [T09_flow-validation.png](../images/evidence/T09_flow-validation.png), [T09_flow-validation-2.png](../images/evidence/T09_flow-validation-2.png) |
| T14 | [T14_api-check-data-ok.png](../images/evidence/T14_api-check-data-ok.png), [T14_api-check-unavailable.png](../images/evidence/T14_api-check-unavailable.png) |
| T15 | [T15_out-of-scope.png](../images/evidence/T15_out-of-scope.png) |
| T16 | [T16_clarification-route.png](../images/evidence/T16_clarification-route.png) |

The original ten-test log from September 2026 is kept in [archive/validation-test-log-sep-2026.pdf](archive/validation-test-log-sep-2026.pdf) for reference. It used an earlier model and flow version, and its T06 result was not confirmed in this retest.
