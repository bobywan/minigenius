<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:ai-environment-rules -->
# AI Development Environment

## Project Memory

Before proposing structural changes, read:

- `.ai/project-context.md` — project objective, stack, constraints
- `.ai/decisions.md` — past architecture decisions (don't re-open without reason)

## Règle impérative : l'agent ne lance rien

L'agent n'exécute jamais `npm run check|lint|format|ci|typecheck|build|prepush|dev`, `tsc`, `next build`/`next dev`, les scripts `lib/exercises/generators/*.check.mjs`, ni curl/navigateur pour « vérifier » l'app. Après une implémentation, il liste les commandes à lancer (une ligne chacune) et l'utilisateur les joue. Écrire un `*.check.mjs` reste permis, l'exécuter non. Exception : demande explicite « lance le check » / « lance les tests ».

## Qualité et sécurité

- Lint et format : Biome seul (`biome.json`). Vérification complète à demander à l'utilisateur : `npm run check` puis `npm run prepush` (`biome ci . && tsc --noEmit && next build`).
- `next.config.ts` pose déjà `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy` (caméra, micro, géolocalisation, paiement coupés) et `Content-Security-Policy` (self + inline Next + workers `blob:`, pas de scripts tiers). Ne pas les supprimer ; tout contenu tiers demande d'adapter la CSP.
<!-- END:ai-environment-rules -->
