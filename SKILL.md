---
name: prompt-hardener
description: Rewrite, review, and migrate prompts for stronger GPT-5.4 and tool-using agent behavior. Use when Codex needs to improve a system prompt, developer prompt, agent prompt, meta-prompt, or reusable instruction file; tighten output contracts; add tool-use, completeness, grounding, or verification rules; choose reasoning effort; or adapt prompts for coding, research, structured-output, vision, or customer-facing workflows.
---

# Prompt Hardener

Improve prompts with minimal, high-leverage changes. Preserve intent, tone, and working constraints; add only blocks that fix a real failure mode.

## Workflow

1. Classify task shape.
- General execution/tool use
- Long-horizon agent
- Coding/terminal
- Research/citations
- Structured output
- Vision/OCR/computer use
- Customer-facing writing/memo

2. Audit current prompt.
- Missing output contract or done criteria
- Weak permission/side-effect gating
- Missing tool persistence or dependency handling
- Incomplete coverage or weak recovery on empty results
- Unsupported claims/citations risk
- Wrong reasoning-effort default
- Excess verbosity, duplication, or conflicting rules

3. Rewrite surgically.
- Keep original role, domain facts, and non-conflicting house style
- Remove duplicate or stale instructions
- Add the smallest useful blocks from [references/pattern-library.md](references/pattern-library.md)
- Scope overrides explicitly when they apply only to one turn or one mode

4. Deliver in user-shaped format.
- If user asked for a prompt, return final prompt first
- If user asked for review, list gaps first, then revised prompt
- State assumptions when runtime/tool details are missing

## Block Selection

- Start with `output_contract`, `default_follow_through_policy`, `instruction_priority`, `verification_loop`
- Add `tool_persistence_rules`, `dependency_checks`, `completeness_contract`, `empty_result_recovery` for long-horizon or tool-heavy flows
- Add `citation_rules`, `grounding_rules`, `research_mode` for research/review/synthesis work
- Add `autonomy_and_persistence`, `user_updates_spec`, `terminal_tool_hygiene` for coding agents
- Add `structured_output_contract` for JSON/SQL/XML or other parse-sensitive outputs
- Add image-detail guidance or `bbox_extraction_spec` only for vision/computer-use/OCR prompts
- Add `personality_and_writing_controls` or `memo_mode` for customer-facing writing
- Add `frontend_tasks` only when frontend design quality is part of the prompt
- Add `missing_context_gating` and `action_safety` when actions are high-impact or partially specified

## Rules

- Prefer the smallest prompt that passes evals; do not paste every block
- Preserve higher-priority system/runtime constraints
- Do not invent tools, citations, schemas, or runtime features the host does not provide
- Keep blocks local and explicit; say what changed, what still applies, and scope
- When migrating an old prompt, change one variable at a time: model, reasoning effort, then prompt blocks

## References

- Use [references/rewrite-checklist.md](references/rewrite-checklist.md) for audit flow and reasoning-effort choice
- Use [references/pattern-library.md](references/pattern-library.md) for condensed, liftable prompt blocks
- Read only the sections needed for the current prompt type
