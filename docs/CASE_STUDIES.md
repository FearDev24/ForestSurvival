# Case studies

## Vertical slice and context handoff

- **Problem:** the project is developed across multiple coding assistants and must preserve decisions, tests and unfinished work.
- **Expected behavior:** a new agent can continue from the repository without relying on a chat transcript.
- **Observed evidence:** `AGENTS.md`, `CLAUDE.md`, `CHATGPT.md`, `docs/HANDOFF.md`, `docs/DECISIONS.md` and `docs/ROADMAP.md` are versioned.
- **Implementation:** the project records task protocols, permanent decisions, phase evidence and next work in the repository.
- **Validation:** the current audit confirmed the files exist and the README now links to the workflow and real captures.
- **Audit evidence (2026-12-07):** all 21 suites were rerun headlessly with the official Godot 4.7.2 console binary; 21/21 exited successfully.
- **Limitation:** this is scripted/headless evidence. Visual QA, Android export and physical-device measurements still require a separate device pass.
- **Human participation:** owner approval of assets and gameplay remains required where documents mark `CANDIDATE` or pending.
- **Commit reference:** pending commit on `portfolio/professional-audit`.

## Performance claims

- **Problem:** a portfolio reader could mistake historical measurements for a current CI guarantee.
- **Decision:** keep the measurements in `docs/HANDOFF.md`, but label them as repository evidence and document device-only validation separately.
- **Result:** the README now distinguishes recorded results from checks reproduced in the current environment.
