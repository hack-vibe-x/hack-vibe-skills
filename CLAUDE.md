# hack-vibe-skills

One repository, one marketplace (`hack-vibe-skills`), one folder per plugin under `plugins/<name>/`.
This series holds domain expertise skills (design, development, and so on). Skills that raise the user's own skill go in the `hack-user-skills` series instead.
The policy for names, language and license is `hack-user-skills-policy:apply-policy`. Follow it.

## What we do here
- Turn insights into reusable skills, test them, and refine their descriptions.
- Create and improve skills with the `skill-creator` plugin (`skill-creator@claude-plugins-official`, enabled for this project in `.claude/settings.json`). Follow it before writing a skill by hand.
- The user speaks Korean. Reply in Korean; keep code identifiers and technical terms as they are.

## Rules
- Each plugin folder is self-contained. Installing copies only `plugins/<name>/`, so nothing in it may reference `../`. Shared code is copied into each plugin, not imported from outside.
- Plugin name is `hack-vibe-skills-<name>` in `plugins/<name>/.claude-plugin/plugin.json` and in the matching `plugins[]` entry of the root `.claude-plugin/marketplace.json` (with `"source": "./plugins/<name>"`). The two must match.
- The domain (`design`, `development`, ...) goes in the entry's `category`. Do not make folders per domain.
- A skill lives in `plugins/<name>/skills/<skill>/SKILL.md`. Folder name and `name` match; `name` is lowercase kebab-case. Put `license: Apache-2.0` in the front matter. Write the `description` in English and include the phrases a Korean user would say.
- Everything a model reads (`SKILL.md`, reference files, comments) is English. READMEs are English on top and Korean at the bottom (after a `---` line and a Korean title heading, as in the root README), with the same sections in the same order.
- When a plugin's `skills/` change, bump that plugin's `version` only. Tag releases as `<name>-v<version>`.
- Adding a plugin: run the apply-policy skill's `scaffold.mjs` (it creates the folder, registers it in the marketplace, and adds a row to the root README), then write the skill with skill-creator and replace every TODO.
- Check everything: run the apply-policy skill's `check.mjs` on the repository root, and `claude plugin validate .` for the marketplace.
- Try a skill locally with `claude --plugin-dir plugins/<name>`. Do not copy skills into `~/.claude/skills/`.
- Write commit messages in English. Commit only when asked.

## Plugins
- anti-ai-slop (design): checks a design, page, UI or UI copy against 60 AI-slop signals.
