# DIARRA IBRAHIMA JR — consignes agents

Site vitrine statique (`index.html`) servi par Cloudflare Workers (`wrangler.jsonc`). Source unique des consignes : Codex lit ce fichier, Claude Code l'importe via `CLAUDE.md`. Skills : `.agents/skills/` (`.claude/skills` est un lien vers ce dossier).

## Directive n°1 — Communication : caveman ultra

Charger [`caveman`](.agents/skills/caveman/SKILL.md) au début de chaque session et répondre en mode **ultra** à chaque réponse, jusqu'à « stop caveman » ou « normal mode ». Suspendre seulement pour alertes de sécurité, confirmations irréversibles ou séquences ambiguës, puis reprendre. Fichiers, commentaires, commits et docs restent en prose normale.

## Directive n°2 — Code : defensive-programming

Charger [`defensive-programming`](.agents/skills/defensive-programming/SKILL.md) avant toute implémentation, correction ou revue de code, et lire ses références avant un travail substantiel : contrats, invariants, bornes, validation aux frontières, erreurs explicites, zéro échec silencieux.
