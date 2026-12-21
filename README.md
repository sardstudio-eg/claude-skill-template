# SKILL.md template for Claude Code and Codex

A small working template for **agent skills** — the `SKILL.md` files that Claude Code, Codex and Cursor load when a request matches their description — plus one complete example skill you can copy and change.

- `skill-template/SKILL.md` — the template: front matter and the four sections that decide whether a skill loads and behaves.
- `skill-template/references/` — two example reference files a skill can pull in.
- `example-arabic-numbers/` — a finished skill: formatting numbers, dates and currency in Arabic interfaces.

## Install

1. Copy the skill folder you want into your skills directory:
   - Claude Code: `.claude/skills/<skill-name>/SKILL.md`
   - Codex: `.agents/skills/<skill-name>/SKILL.md`
   - Cursor: `.cursor/skills/<skill-name>/SKILL.md` (Cursor also reads `.agents/skills/`)
2. Ask for the task normally. The skill loads when its description matches the request.

## What makes a skill actually work

- **The description is the trigger.** A skill loads by its description, not by its name. Put the words the user will actually type into it.
- **Steps, not advice.** "Check X before Y" beats "be careful with X".
- **One reference per topic.** When a skill file gets long, split it into `references/`.
- **Tell the skill when to stop.** Any task involving money, a signature or someone else's account should stop and ask.

## Links

- Free download, with the same files packaged as a ZIP: [قالب مهارة جاهز (SKILL.md) — مجانًا](https://sardstudio.gumroad.com/l/skill-template)
- Ready-made skills for Arabic content work, KDP and Notion: [Skills Library Bundle](https://sardstudio.gumroad.com/l/skills-library-bundle)

The paid packs on Gumroad are separate products with their own terms; this repository is not part of them.

## License

MIT — use it, change it, ship it, including in client work. Keep the copyright notice.
