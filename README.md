# Design Details skill

A skill for AI agents that design and build ambitious website pages with a designer in the loop, using real reference sections from the [Design Details](https://designdetails.io) MCP.

Six steps: brief, hunt for the boldest references, two directions (then stop), plan every section, build, check with designer review rounds (then show).

## Use it

- **Claude Code / agents that read skills:** copy this folder into your skills folder (for example `.claude/skills/design-details/`).
- **ChatGPT or any other chat AI:** give it `SKILL.md` and the files in `references/`, then your brief.

The seven built-in art directions are Modern SaaS, Editorial, Swiss, Warm craft, Raw, Playful and Atmospheric. Each has its own Markdown file. Choose from the [art direction menu](references/flavours.md) or name one in the brief.

For a software homepage, ask for **Modern SaaS** to use the built-in art direction. For example, “Use Modern SaaS without MCP. Give me two complete desktop pages for this brief.” The variants share the brief and style but lead with different product moments. See [Modern SaaS](references/modern-saas.md).

## Connect the MCP

Add `https://designdetails.io/api/mcp` as a remote MCP server in your AI client. Clients without MCP can use the read-only GET form, for example:

`https://designdetails.io/api/mcp?tool=search_sections&args={"q":"headline split around a photo"}`

## Files

- `SKILL.md`: the six steps
- `references/flavours.md`: the flavour menu the designer chooses the look from
- `references/craft.md`, `tells.md`, `motion.md`: build rules
- `references/review.md`, `designer-review.md`: review and designer rounds
- `references/mcp.md`: how to use the MCP
- `scripts/check-page.mjs`: a page checker that runs in a real browser (`npm i -D playwright && npx playwright install chromium`, then `node scripts/check-page.mjs page.html`)
- `scripts/look-log.mjs`: draws a flavour and records each page's look, so your next page does not repeat it
- `CREDITS.md`: open-source skills whose ideas this one learned from
