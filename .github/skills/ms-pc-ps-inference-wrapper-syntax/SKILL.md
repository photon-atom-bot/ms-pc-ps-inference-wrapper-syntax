---
name: ms-pc-ps-inference-wrapper-syntax
description: Use when changing or reviewing this repository’s pinned upstream PowerShell inference-wrapper syntax validation, workflow wiring, or documented validation claims.
---

# ms-pc-ps-inference-wrapper-syntax

This repository is a consumer of one validator from a pinned upstream reusable workflow; it is not the implementation of the inference wrapper. Its documented purpose is to check statically whether the PowerShell grammar of the LLM inference command-line entry point parses, and to report parse errors.

## Workflow

1. Read the repository README and the relevant workflow under `.github/workflows/` before editing. Confirm the validator ID, trigger conditions, and pinned upstream revision from the current repository files rather than assuming they have not changed.
2. Keep edits limited to the consumer workflow and documentation unless the request explicitly concerns another in-scope artifact. Do not recreate or patch the upstream inference script here.
3. If intentionally upgrading the upstream suite/source revision, follow the README’s instruction to update both pins together. Review the resulting workflow diff to ensure it still invokes the intended validator.
4. Verify only what the change calls for. For workflow or documentation edits, inspect the diff and check consistency with the README. For the syntax-only validation, rely on the configured upstream validator or its reported result; the documented parser invocation uses PowerShell 7 (`pwsh`). Do not claim a check passed unless an actual result is available.
5. Report the changed files and the evidence observed (for example, workflow wiring, configured validator, or a returned parse result). State unverified items and limitations explicitly.

## Boundaries and safety

- Treat this repository as a validation consumer, not as proof of upstream implementation behavior. Parse success establishes syntax analysis only; it does not establish runtime execution, backend operation, model compatibility, or hardware behavior.
- Do not infer undocumented APIs, behavior, or test coverage. The README says there is no dedicated test file and identifies the upstream syntax validator as the check.
- Do not run inference, backend, or hardware-affecting workloads to validate syntax. If asked to benchmark or assess performance, avoid expensive or hardware-affecting workloads unless the user explicitly asks for them; explain that such work is outside the syntax check and obtain explicit direction before running it.
- Keep claims tied to files or actual command/workflow results. If upstream files or a validation result are unavailable, say so rather than implying they were inspected or tested.
