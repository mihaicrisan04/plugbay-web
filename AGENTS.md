# Plugbay web

Show multi-client developers how `plugbay.toml` isolates MCP servers and accounts in ten seconds. Lead with Homebrew, then GitHub and Cargo. Verify claims and commands against `../plugbay/README.md`, `../plugbay/docs/plan.md` and real output. Keep copy and terminal examples in `src/data/plugbay.ts`. Check local `docs/research/{content-inventory,canonical-world}.md` when available. Skip version, release and usage claims.

## Design

Follow `DESIGN.md`, `PRODUCT.md` and `.impeccable/surfaces/src-pages-index-astro.md`. Keep the blueprint grid meaningful, violet ink, 1px lines, Big Shoulders and Commit Mono, red only for the correction. Show real config and terminal output. Only the elevation moves. Respect reduced motion. Keep Astro static with CSS and small scripts unless a feature needs an island.

Use the skill that fits the task. Choose `impeccable` for design and critique, `prototype` for alternatives in this checkout, `animate` for new motion, `review-animations` for audits, `animation-performance` for frame drops and `gestures` for touch interactions.

Use current logos in `../plugbay/docs/assets/`. For artwork use [Paper](https://app.paper.design/file/01M73K4HZSZX13DKRHA2EWA506) after reading its `paper-mcp-instructions` guide. Mihai's edits on S1 Distilled sheet (12I-0) win. Export to `src/assets/`. After replacing the light mask run `sh scripts/dark-masks/build.sh`. Scale cable traces in `patch-bay.json` if dimensions change.

## Verify and deploy

- Run `bun run verify` (includes production-build Playwright on port 4322). Check mobile and desktop in light and dark. Use `astro dev --background`, `bun scripts/shot.ts <route> --full`, then `astro dev stop`.
- Vercel project `plugbay-web` deploys pushes to `main` to plugbay.mihaicrisan.com. Other branches and `vercel deploy` create previews. A direct request authorizes that push or deploy. Use `vercel deploy --prod` for an explicitly requested production deployment.
