# SDD ledger — plan: docs/superpowers/plans/2026-12-10-create-todo-split.md

Exécution native inline, branche `feat/calendar-todos` (checkout principal ~/dev/mcp-server-calendar,
pas de worktree ni workspace SDD : refus de l'utilisateur reconduit du plan 2026-11-24).
Pré-flight : Task 2 consomme `createTodo` public + `createEvent` épuré de Task 1 (interfaces
exactes dans le plan) → aucun conflit ; Task 3 consomme les commits de 1-2 → rien à trancher.
Ruling d'ouverture : TDD obligatoire partout sauf l'E2E live (vérification, pas du code produit).

Task 1: Ruling: RED runtime impossible — `private` TS est compile-time only et `createTodo`
déjà implémenté en privé avec le bon corps — les tests réécrits servent de filet du refactor
(phase REFACTOR sous vert), la nouveauté runtime réelle est l'outil MCP de Task 2, vérifiée
par l'E2E live — coût si faux : un bug dans le corps de createTodo passerait, mais ce corps
est couvert par les 2 tests réécrits et l'E2E live du 2026-12-08.
Task 1: Ruling: le handler MCP d'index.ts est tronqué dès ce commit (call site + déstructuring)
— la signature createEvent et son unique call site doivent changer ensemble pour garder la
build verte à chaque commit (contrainte repo) — le nettoyage du schéma reste en Task 2 —
coût si faux : un appel MCP périmé sur create_event entre les deux commits verrait ses
params todo silencieusement ignorés, comportement identique au state final.
Task 1: complete (commits 8ead23e, tests: npm test → 61/61 PASS)

Task 2: complete (commit e1d95ce ; pas de harness tool-level dans le repo, prévu au plan ;
E2E live createTodo due datetime "2026-12-20 15:00:00" → créée, listée (due normalisée
"2026-12-20" par l'API), priority/progress OK, suppression OK ; npm test → 61/61 PASS)
