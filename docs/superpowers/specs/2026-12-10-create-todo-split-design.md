# Design : outil `calendar_create_todo` dédié (suite #73)

## Intent et pourquoi

`createEvent` cumule 11 paramètres positionnels couvrant events et todos ; transposer
`dueDate` et `priority` ne se voit pas au typage (ruling différé au ledger 2026-11-24).
Décision : dédier la création des tâches, côté client ET côté surface MCP, et rendre
`calendar_create_event` 100% events.

## Approches considérées

1. **Client seulement** : `createTodo` public + routage par `type` dans l'outil existant.
   Rejeté : le schéma MCP reste une union (start/end/attendees visibles pour créer une tâche).
2. **Options object** : un seul `createEvent({...})`. Rejeté : garde l'union.
3. **Outil dédié `calendar_create_todo`** (choisi) : schéma propre par type, symétrique avec
   `calendar_list_todos` ; les consommateurs MCP (LLM) ne peuvent plus se tromper de
   catégorie. Coût : c'est le dernier moment bon marché pour retirer `type` du schéma de
   create (après release, ce serait breaking). Approche approuvée par l'utilisateur (« GO B »).

## Design

- Client : `createTodo` passe public (signature inchangée : `title, description, dueDate,
  priority, progress, calendarId?`, déjà implémenté en privé). `createEvent(title, start,
  end, description, attendees, rrule, calendarId?)` perd `type`/`dueDate`/`priority`/
  `progress` et sa branche todo.
- Outils MCP : nouveau `calendar_create_todo` (`title`, `description?`, `due_date?`,
  `priority?`, `progress?`, `calendar_id?`) ; `calendar_create_event` perd `type`,
  `due_date`, `priority`, `progress`.
- L'update ne bouge pas : le `type` y sert de garde-fou fail fast sur un ID existant
  (ruling 2026-12-10), `calendar_update_todo` différé (ledger 2026-11-24).
- Tests : les 2 tests de création de tâche appellent `createTodo` directement ; pas de
  harness tool-level dans le repo, donc pas de test nouveau type.
- README à jour ; PR #90 mise à jour (commit + description).

## Non-goals

- Pas de `calendar_update_todo`.
- Pas de gestion des alarmes (#74, backlog).
