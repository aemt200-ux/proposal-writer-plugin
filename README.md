# proposal-writer-plugin

A Claude plugin bundle for [proposal-writer](https://github.com/aemt200-ux/proposal-writer), a free skill that turns a client brief, call notes, or an email thread into a one-page freelance proposal.

## What it does

It writes one page with six sections, in this order: what the client asked for, what they get, up to two priced options, a timeline, what is not included, and the next step.

It asks for missing facts instead of inventing a price or a deadline. If no budget was mentioned, it writes a range and says what the range depends on. It does not promise results, income, or rankings.

## What is in this repository

- `.claude-plugin/plugin.json` - the plugin manifest
- `skills/proposal-writer/SKILL.md` - the skill itself, the same file as in the original repository

## Install

The skill alone, without the plugin wrapper:

```bash
git clone https://github.com/aemt200-ux/proposal-writer ~/.claude/skills/proposal-writer
```

In Claude in the browser or the desktop app, download `proposal-writer.zip` from the [original repository](https://github.com/aemt200-ux/proposal-writer) and upload it under Customize > Skills > Add.

## Licence

MIT. See [LICENSE](LICENSE).

## Note on how this was made

Written with AI assistance for this account. The repository is the public source of truth for what the skill does.
