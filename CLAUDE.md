# hack-vibe-skills

One repository, one marketplace (`hack-vibe-skills`). Items are grouped by domain and by kind:

```
skills/<domain>/<name>/     a skill with no hooks (SKILL.md at the folder root, no plugin.json)
plugins/<domain>/<name>/    a plugin that needs hooks or agents (plugin.json, skills/<skill>/SKILL.md)
bundles/<domain|all>/       a plugin with no content that depends on the items of a domain, or on every domain bundle
```

This series holds domain expertise skills (design, development, and so on). Skills that raise the user's own skill go in the `hack-user-skills` series instead.
The policy for names, language and license is `hack-user-skills-policy:apply-policy`. Follow it.

## What we do here
- Turn insights into reusable skills, test them, and refine their descriptions.
- Create and improve skills with the `skill-creator` plugin (`skill-creator@claude-plugins-official`, enabled for this project in `.claude/settings.json`). Follow it before writing a skill by hand.
- The user speaks Korean. Reply in Korean; keep code identifiers and technical terms as they are.

## Rules
- Each item folder is self-contained. Installing copies only that folder, so nothing in it may reference `../`. Shared code is copied into each item, not imported from outside.
- Item name is `hack-vibe-skills-<name>` in its marketplace entry (and in `plugin.json` for a plugin). The entry's `category` is the domain folder. Names are unique across domains and never equal a domain name or `all`.
- A skill's entry has `"strict": false`, `"skills": ["./"]` and a `version`; the skill needs no `plugin.json`. Use a plugin only when hooks or agents are needed.
- Every domain has a bundle `hack-vibe-skills-<domain>` that depends on exactly that domain's items, and `hack-vibe-skills-all` depends on exactly the domain bundles. The scaffold script keeps these in step; check.mjs fails when they differ.
- When an item changes, bump that item's `version` only (the entry for a skill, `plugin.json` and the entry for a plugin). Tag releases as `<name>-v<version>`.
- Adding an item: run the apply-policy skill's `scaffold.mjs <series folder> <name> --domain <domain> [--kind skill|plugin]`, then write the skill and replace every TODO.
- Check everything: run the apply-policy skill's `check.mjs` on the repository root.
- Everything a model reads (`SKILL.md`, reference files, comments) is English. READMEs are English on top and Korean at the bottom, with the same sections in the same order. Put `license: Apache-2.0` in `SKILL.md` front matter and write the `description` in English with the phrases a Korean user would say.
- Try an item locally with `claude --plugin-dir <item folder>`. Do not copy skills into `~/.claude/skills/`.
- Write commit messages in English. Commit only when asked.

## Items
- anti-ai-slop (design, skill): checks a design, page, UI or UI copy against 60 AI-slop signals.
