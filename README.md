# Skills

My personal collection of agent skills. I’m moving the ones I’ve written
from my dotfiles one at a time, as I revisit the workflows they support.

Each skill lives in its own directory under [`skills/`](skills/).
Start with `skills/<name>/SKILL.md` and keep any scripts, examples, or
references alongside it.

For each move, I check what depends on my local setup. I try the skill
from this repo on a real task before retiring the copy in my dotfiles.

## Install from a local checkout

Claude Code and Codex use the same [skills directory](skills/). Run the
commands for your tool from the root of this checkout. The plugin starts
empty and will gain skills as I migrate them.

### Claude Code

```sh
claude plugin marketplace add "$PWD"
claude plugin install doodla-skills@doodla
```

### Codex

```sh
codex plugin marketplace add "$PWD"
codex plugin add doodla-skills@doodla
```

## Release a change

Bump the version in both [Claude's manifest](.claude-plugin/plugin.json)
and [Codex's manifest](.codex-plugin/plugin.json) together. Both marketplaces
point at the repository root, so each skill only needs one copy.
