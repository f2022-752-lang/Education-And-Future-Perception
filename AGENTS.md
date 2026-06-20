# AGENTS.md — Repo guidance for AI coding agents

Purpose
- Provide minimal, actionable instructions so code-assist agents can be immediately productive with this small static site.

Guiding principles for agents
- Link, don't embed: prefer linking to existing docs and files in this repo.
- Minimal by default: include only repository-specific behaviour an agent cannot discover automatically.
- Be concise and actionable: short commands, file pointers, and common pitfalls.

Quick actions
- Preview in browser: open [index.html](index.html) in a browser.
- Serve locally (recommended for development): `npx http-server .` or `npx serve .` from the repo root.

Build / test
- This repo has no `scripts` in [package.json](package.json). There is no build step — it's a static site.

Key files and structure
- Root: [index.html](index.html)
- Styles: [css/styles.css](css/styles.css)
- JavaScript: [js/app.js](js/app.js), [js/questions.js](js/questions.js), [js/scoring.js](js/scoring.js)
- Assets: [assets/](assets/)
- Project manifest: [package.json](package.json)

Conventions and notes
- This is a client-only static site. Avoid introducing backend assumptions.
- Keep changes small and isolated; test by opening `index.html` or running the local static server.

When creating follow-up customizations
- Consider small skills for: linting HTML/CSS/JS, running a local server, or automating accessibility checks.

If you need more
- Ask for targeted agent instructions (frontend, tests, or CI) and I will extend this file or add a dedicated skill.
