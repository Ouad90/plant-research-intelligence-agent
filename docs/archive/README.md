# Archive: September 2026 course submission

These documents describe the **earlier version** of the agent, as submitted for the course in September 2026. They are kept for reference and are **not** the current results.

| File | Contents |
|---|---|
| [presentation-slides.pdf](presentation-slides.pdf) | Course presentation. Slides 7–10 use illustrative example conversations; slide 11 describes intended value, not measured results |
| [project-summary.pdf](project-summary.pdf) | Project summary |
| [agent-brief.pdf](agent-brief.pdf) | Agent brief |
| [combined-project-evidence.pdf](combined-project-evidence.pdf) | Evidence pack submitted with the course work |
| [validation-test-log-sep-2026.pdf](validation-test-log-sep-2026.pdf) | Original ten-test log |

The recording of the presentation is in [demo/](../../demo/plant-research-agent-presentation.mp4).

**How the September version differs from the current one**

- Three routes (knowledge, live status, human review); the clarification route was added later.
- No API response check and no source citations.
- The Reject path of the human-review step had no reply connected. The September log recorded T06 as passing; the December retest did not confirm this, and the path was fixed.
- Ten test cases instead of sixteen, run on a different Gemini model.

For the current flow and results, see the [README](../../README.md) and the [December 2026 validation test log](../validation-test-log.md).
