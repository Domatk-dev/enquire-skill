# enquire

An agent skill that makes your AI coding agent ask multiple-choice questions about anything it is unsure of, instead of making assumptions.

Works with **Claude Code**, **Claude app**, **OpenAI Codex** and **Google Antigravity** (all use the same `SKILL.md` format).

## Install

Pick the line for your tool. Each one puts the skill in that tool's global skills folder.

**Claude Code**

```bash
git clone https://github.com/Domatk-dev/enquire-skill ~/.claude/skills/enquire
```

**OpenAI Codex**

```bash
git clone https://github.com/Domatk-dev/enquire-skill ~/.codex/skills/enquire
```

**Google Antigravity**

```bash
git clone https://github.com/Domatk-dev/enquire-skill ~/.gemini/config/skills/enquire
```

Older Antigravity builds read `~/.gemini/antigravity/skills/` instead.

**One project only (Codex and Antigravity)**: run this inside the project folder:

```bash
git clone https://github.com/Domatk-dev/enquire-skill .agents/skills/enquire
```

**Claude app (claude.ai)**: download `enquire.zip` from this repo's [Releases](https://github.com/Domatk-dev/enquire-skill/releases) and upload it under **Settings → Capabilities → Skills**.

Restart the tool after installing if the skill doesn't show up.

## Use

| Tool | How to trigger |
|---|---|
| Claude Code / Claude app | `/enquire`, or say "don't assume anything" |
| Codex | `$enquire`, or say "don't assume anything" |
| Antigravity | say "enquire" or "don't assume anything" |
