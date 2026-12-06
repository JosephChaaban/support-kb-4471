# The kb as the desk sees it

`npm install && npm run build` renders the kb from `src/` with SvelteKit and mdsvex. This folder is that build, committed.

- New page: `kb/incidents/4471/problems/index.html` (source: `src/routes/kb/incidents/4471/problems/+page.svx`)
- The same page as an image: `kb/incidents/4471/problems/page.png`

Its tables and the desk ref are computed at render time by the kb's own components (`ProblemSplit.svelte`, `RenderStamp.svelte`).
