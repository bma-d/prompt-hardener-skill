# Rewrite Checklist

Use this flow when reviewing or rewriting a prompt.

## 1. Frame task

- What is the prompt for: execute, code, research, transform, write, see, or act?
- What must the model produce?
- What can go wrong: wrong format, weak grounding, early stop, unsafe action, style drift?

## 2. Keep vs change

- Keep working role/personality/domain facts
- Keep proven runtime/tool constraints
- Remove duplicate, vague, or conflicting instructions
- Replace generic "be careful" language with explicit checks

## 3. Add only needed controls

| Failure mode | Add |
|---|---|
| Output too loose | `output_contract` |
| Asks too often or acts too fast | `default_follow_through_policy` |
| Mid-thread override confusion | `instruction_priority` + scoped `task_update` |
| Stops after partial work | `completeness_contract` |
| Skips lookup prerequisites | `tool_persistence_rules` + `dependency_checks` |
| Gives up on empty retrieval | `empty_result_recovery` |
| Weak citations or unsupported claims | `citation_rules` + `grounding_rules` |
| Parse breakage | `structured_output_contract` |
| Unsafe or high-impact actions | `verification_loop` + `missing_context_gating` + `action_safety` |
| Coding agent drift | `autonomy_and_persistence` + coding `user_updates_spec` + `terminal_tool_hygiene` |

## 4. Choose reasoning effort

- `none`: deterministic transforms, fast workflow steps, light action selection
- `low`: execution tasks with some ambiguity, coding tasks needing modest judgment
- `medium`: multi-document review, research, conflict resolution, strategy writing
- `high`: long-horizon agents or research where evals show clear gain
- `xhigh`: avoid by default; use only when evals justify cost/latency

Add prompt-contract fixes before raising reasoning effort.

## 5. Runtime notes

- Long-running Responses API agents: preserve assistant `phase`
- Long sessions with compaction: keep prompt behavior functionally identical after compaction
- Tool-heavy agents: make tool boundaries explicit; do not blur shell/edit/runtime responsibilities

## 6. Delivery defaults

- If asked to rewrite: return revised prompt plus short change log
- If asked to review: list gaps first, then suggested edits
- If context is missing: label assumptions or leave placeholders instead of inventing host details
