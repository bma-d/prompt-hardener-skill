# Prompt-hardener skill

This repository contains the `prompt-hardener` Codex skill plus a local raw guidance snapshot.

Source provenance:
- Guidance source: [OpenAI prompt guidance](https://developers.openai.com/api/docs/guides/prompt-guidance)
- Local reference snapshot: `codex-prompt-guidance-raw.txt`

Contents:
- `SKILL.md`
- `agents/openai.yaml`
- `references/`
- `codex-prompt-guidance-raw.txt`

## Install

Clone the repo, create the target skill directory, then copy the skill contents into `~/.codex/skills/prompt-hardener`:

```bash
git clone https://github.com/bma-d/prompt-hardener-skill.git
mkdir -p ~/.codex/skills/prompt-hardener
cp -R prompt-hardener-skill/SKILL.md prompt-hardener-skill/agents prompt-hardener-skill/references ~/.codex/skills/prompt-hardener/
```
