# RUMI Good Writing

A writing skill for AI agents, from [RUMI](https://rumi.run). It helps an agent draft, rewrite, edit, or review prose so that it is **useful, clear, and yours**.

It is built on Addy Osmani's article ["Good writing, with or without an agent"](https://x.com/addyosmani/status/2130198795678015606): good writing is useful, clear, and yours, and only the last of those is out of reach for a model. The skill focuses on what only the author can supply (experience, measured numbers, mistakes, opinions worth defending), interviews the author instead of inventing that material, and treats AI patterns as a late-stage check rather than the main job.

## What it does

| Mode | Use when | Output |
|---|---|---|
| Draft | You want a new piece | Interview if your material is missing, then the draft, then what is still missing |
| Rewrite | You want an existing draft improved | Revised draft, key changes, questions for you |
| Review | You want feedback | Diagnosis and ranked findings, no replacement draft |
| Remove AI flavor | You want to humanize or de-slop a draft | Revised draft, plus a substance check |

Ground rules in every mode: never invent facts or experiences, keep the author's voice, do not perform fake humanness, respect the medium, change no more than asked, and leave quotes, code, and links untouched. It works in English and Chinese.

## Contents

```
rumi-good-writing/
├── README.md
├── LICENSE
└── skills/
    └── good-writing/
        ├── SKILL.md                 Main instructions: ground rules, modes, workflow, output
        └── references/
            ├── checklist.md         Final checklist; (A) marks items from the article, (S) marks additions
            └── ai-patterns.md       AI patterns from the article, plus common and Chinese patterns
```

## Installation

The [Agent Skills spec](https://agentskills.io/specification) requires the folder name to match the `name` field in `SKILL.md`, so install the folder as `good-writing/`.

### Skills CLI

```bash
npx skills add rumi-run/open
```

This has not been tested for this repository yet.

### Codex

Codex reads skills from `~/.agents/skills/` (user-wide) or `.agents/skills/` in a repository ([Codex skills docs](https://developers.openai.com/codex/skills)).

```bash
mkdir -p ~/.agents/skills
cp -r skills/good-writing ~/.agents/skills/good-writing
```

Restart Codex if the skill does not appear. Invoke it with `$good-writing`, or let Codex pick it up when the task matches.

### Claude Code

```bash
mkdir -p ~/.claude/skills
cp -r skills/good-writing ~/.claude/skills/good-writing
```

### ChatGPT

If your account has Skills: in the sidebar, go to Plugins, then the Skills tab, then Add, then Upload from your computer ([Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)). The Help Center lists Business, Enterprise, Healthcare, and Edu accounts; check whether your plan has access. Upload a ZIP whose single top-level folder is `good-writing/` with `SKILL.md` inside.

On any plan, you can also paste `SKILL.md` into a ChatGPT project's instructions and upload the `references/` files to that project.

### Any other assistant

Paste the contents of `skills/good-writing/SKILL.md` into the system prompt, custom instructions, or project instructions.

## Sources and credits

- Core principles: Addy Osmani, "Good writing, with or without an agent".
- Workflow ideas such as modes, interview-before-drafting, and safeguards are informed by popular public writing and humanizer skills, including [blader/humanizer](https://github.com/blader/humanizer), [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh), [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop), and [addyosmani/clarity](https://github.com/addyosmani/clarity). No text was copied from them.
- Supplementary AI patterns draw on [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).

## License

[MIT](LICENSE). Use, adapt, and share freely.
