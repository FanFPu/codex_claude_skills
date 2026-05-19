# codex_one

`codex_one` is an agent skill for creating safe one-command installers and migration packages for user-owned Codex and Claude skills.

It is designed for workflows such as:

- packaging user-owned skills into a GitHub repository
- creating `install.sh` and `installer/skills-manifest.json`
- installing selected skills into `~/.codex/skills` and/or `~/.claude/skills`
- detecting official or proprietary skills without copying their contents into a public repository
- preventing credentials, browser tokens, session URLs, and restricted third-party content from entering installers

## Install

Clone this repository and copy the skill into Codex:

```bash
git clone git@github.com:FanFPu/codex_claude_skills.git
mkdir -p ~/.codex/skills/codex_one
cp -R codex_claude_skills/* ~/.codex/skills/codex_one/
```

Then invoke it in Codex. The folder and display name are `codex_one`; the skill trigger name uses Codex-compatible kebab-case:

```text
$codex-one
```

## Safety Rule

Public repositories should include only user-owned skills. Claude/Codex official or proprietary skills should be treated as detect-only items unless the user is working in a private repository and explicitly confirms redistribution rights.
