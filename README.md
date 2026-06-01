# agent-skills

A personal collection of **agent skills** for AI coding agents — reusable, self-contained instruction packets that teach an agent how to perform a specific task well.

Each skill lives in its own directory under [`skills/`](skills/), with a `SKILL.md` file (the instructions the agent loads) plus any supporting reference material. Skills are designed to be dropped into an agent's skill directory and invoked when the agent recognizes a matching request.

> **Compatibility note:** These skills are authored and tested with [Claude](https://www.anthropic.com/claude) (primarily via Claude Code). They use the [Anthropic Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) format. They should be portable to other agents (e.g. GPT-based tools) that can read Markdown instructions, but they have **not** been tested outside of Claude. Treat cross-agent use as experimental.

## What's a skill?

A skill is just a folder containing a `SKILL.md` file with YAML frontmatter:

```
skills/
└── skill-name/
    ├── SKILL.md          # the instructions, with name + description frontmatter
    └── references/       # optional: examples, rubrics, data the skill reads on demand
```

The frontmatter `description` is what the agent uses to decide *when* to load the skill, so it's written to match the kinds of requests the skill handles. The body is the actual guidance the agent follows once loaded.

```markdown
---
name: skill-name
description: >-
  What this skill does and when to use it. Written to be matched against
  user requests, including phrasings that don't name the skill directly.
---

# Title

The instructions the agent follows...
```

Keeping reference material (worked examples, rubrics, lookup tables) in a `references/` subfolder lets the agent pull it in only when needed, instead of bloating the always-loaded `SKILL.md`.

## Available skills

| Skill | What it does |
|---|---|
| [`audit-issue`](skills/audit-issue/SKILL.md) | Scores a software issue/ticket/work item (0–5) for how well-specified it is *before* it's handed to an LLM coding agent. Flags gaps across five dimensions and suggests concrete fixes. |

## Using these skills

### With Claude Code

Skills can be installed at the user level (available everywhere) or the project level (available in one repo).

- **User level:** copy or symlink a skill folder into `~/.claude/skills/`
- **Project level:** copy or symlink it into `.claude/skills/` inside your repo

For example, to make every skill in this repo available globally via symlink:

```bash
git clone git@github.com:ebinion/agent-skills.git
for skill in agent-skills/skills/*/; do
  ln -s "$(pwd)/$skill" ~/.claude/skills/
done
```

Claude Code discovers skills automatically and loads one when a request matches its `description`. You can also invoke a skill explicitly with `/skill-name`. See the [Claude Code skills docs](https://docs.claude.com/en/docs/claude-code/skills) for details.

### With other agents

Any agent that can read instructions from disk can use these — point it at the relevant `SKILL.md`, or paste the contents into your prompt/context. The instructions themselves are plain Markdown and agent-agnostic; only the discovery/invocation mechanism is Claude-specific. Again: untested outside Claude, so verify behavior before relying on it.

## Adding a skill

This repo isn't accepting contributions, but if you fork it to build your own:

1. Create a new directory named after the skill (kebab-case) under `skills/`.
2. Add a `SKILL.md` with `name` and `description` frontmatter. Write the `description` to cover the *situations* the skill applies to, not just a label — that's what drives automatic discovery.
3. Put examples, rubrics, or lookup data in a `references/` subfolder and have `SKILL.md` reference them, so they load only when needed.
4. Keep the body focused on procedure and judgment the agent wouldn't already have.

## License

[MIT](LICENSE) © Zeke Binion
