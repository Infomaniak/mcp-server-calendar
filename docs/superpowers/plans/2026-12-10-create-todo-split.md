# Create Todo Split Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Dédié la création des tâches : `createTodo` public côté client + outil MCP `calendar_create_todo`, et `calendar_create_event` redevient 100% events.

**Architecture:** Le client possède déjà `createTodo` en privé avec la bonne signature : on le rend public, on retire la branche todo de `createEvent` (et ses 4 params), puis on expose le nouvel outil MCP et on nettoie le schéma de `calendar_create_event`. Update inchangé (le `type` y sert de garde-fou).

**Tech Stack:** TypeScript (tsc), node:test, zod (schémas MCP), gh CLI.

**Spec:** `docs/superpowers/specs/2026-12-10-create-todo-split-design.md`

## Global Constraints

- Branche `feat/calendar-todos`, push vers la PR #90 existante (pas de nouvelle PR, pas de merge).
- Commits courts, conventions Infomaniak (skill commit) ; types `ref`/`feat`/`docs`.
- `.idea/` jamais commité.
- Suite complète verte à chaque tâche (61/61 avant, 61/61 après : les 2 tests de création sont réécrits, pas ajoutés).

## Review Focus

- Appelant MCP périmé qui envoie `type`/`due_date`/`priority`/`progress` à `calendar_create_event` : zod retire les clés inconnues, le chemin events exige start/end et échoue avec « start and end are required for events ». Attendu : erreur claire, jamais une tâche créée en silence. (Pas de harness tool-level dans le repo : vérifié par inspection + live.)
- `due_date` au format datetime « YYYY-MM-DD HH:mm:ss » via `createTodo` : le backend l'accepte (regex `[0-9]{4}-...(\s[0-9]{2}:[0-9]{2}:[0-9]{2})?`). Testé live (E2E task 3 avec ce format).
- Descriptions d'outils exactes pour les consommateurs LLM (create_event sans mention todo, create_todo explicite, update inchangé) : relecture manuelle.
- Garde `type` sur update intact : tests existants (2 tests du describe update) restent verts.

---

### Task 1: Client, `createTodo` public et `createEvent` épuré

**Files:**
- Modify: `src/calendar-client.ts:193-246` (signature createEvent, visibilité createTodo)
- Test: `tests/todos.test.mjs` (describe « createEvent tasks (issue #73) »)

**Interfaces:**
- Produces: `createTodo(title: string, description: string | undefined, dueDate: string | undefined, priority: number | undefined, progress: number | undefined, calendarId?: string): Promise<any>` (public)
- Produces: `createEvent(title: string, start: string | undefined, end: string | undefined, description: string | undefined, attendees: string | undefined, rrule: string | undefined, calendarId?: string): Promise<any>` (plus de param type/dueDate/priority/progress)

- [ ] **Step 1: Réécrire les 2 tests de création de tâche (RED)**

Dans `tests/todos.test.mjs`, renommer le describe en « task and event creation (issue #73) », puis :

- Test « type=todo posts a task body... » devient « createTodo posts a task body without start/end and without profile lookup » : `await client.createTodo("Envoyer l'assurance", "le document", "2026-12-01")` ; mêmes assertions (body.type "todo", title, description, due_date, progress 0, priority 0, calendar_id 1, pas de start/end/fullday/freebusy/attendees, pas d'URL /profile).
- Test « type=todo keeps explicit progress and priority » devient « createTodo keeps explicit progress and priority » : `await client.createTodo("Tâche", undefined, undefined, 5, 80)` ; progress 80, priority 5, pas de clé due_date.
- Test « creating an event without type keeps the event behavior » renommé « createEvent posts an event body with start and end » (assertions inchangées : type "event", start, end).

- [ ] **Step 2: Run test to verify it fails**

Run: `npm run build && node --test tests/todos.test.mjs`
Expected: FAIL, `client.createTodo is not a function`

- [ ] **Step 3: Implémenter dans `src/calendar-client.ts`**

Rendre `createTodo` public (retirer `private`, ligne 246). Dans `createEvent` : supprimer le param `type` (et ses 3 suivants) et le bloc `if (type === "todo") { return this.createTodo(...) }` (lignes 194-196). Le reste inchangé.

- [ ] **Step 4: Run test to verify it passes**

Run: `npm run build && npm test`
Expected: 61/61 PASS

- [ ] **Step 5: Commit**

```bash
git add src/calendar-client.ts tests/todos.test.mjs
git commit -m "ref(calendar): Split task creation into a public createTodo"
```

### Task 2: Surface MCP, `calendar_create_todo` et schéma épuré

**Files:**
- Modify: `src/index.ts` (outil calendar_create_event ~lignes 98-120, nouveau outil calendar_create_todo)
- Modify: `README.md` (section outils)

**Interfaces:**
- Consumes: `calendarClient.createTodo(...)` (Task 1)
- Produces: outil MCP `calendar_create_todo` : `title` (requis), `description?`, `due_date?` (« YYYY-MM-DD » ou « YYYY-MM-DD HH:mm:ss »), `priority?` (int 0-10, 0 = none), `progress?` (0-100), `calendar_id?`

- [ ] **Step 1: Éditer `src/index.ts`**

`calendar_create_event` : description « Create a new Infomaniak calendar event. Events require start/end », schéma réduit à `title, start, end, description, attendees, rrule, calendar_id` (retirer `type`, `due_date`, `priority`, `progress`), handler `calendarClient.createEvent(title, start, end, description, attendees, rrule, calendar_id)`. Nouvel outil `calendar_create_todo` juste après : description « Create a new Infomaniak calendar task (to-do). Tasks use a due date instead of start/end times », schéma `title, description?, due_date?, priority?, progress?, calendar_id?` (descriptions reprises de l'ancien create_event, taggées « task »), handler `calendarClient.createTodo(title, description, due_date, priority, progress, calendar_id)`.

- [ ] **Step 2: Build + suite**

Run: `npm run build && npm test`
Expected: 61/61 PASS (pas de harness tool-level : les tests couvrent le client)

- [ ] **Step 3: E2E live via le client built**

Script node contre `dist/calendar-client.js` avec le token réel : `createTodo` avec `due_date: "2026-12-20 15:00:00"` (format datetime, pins le Review Focus), vérifier via `listTodos`, puis supprimer via `deleteEvent`. Attendu : création OK, due visible dans le listing.

- [ ] **Step 4: README**

Section outils : retirer `type`/`due_date`/`priority`/`progress` de `calendar_create_event`, ajouter `calendar_create_todo` avec ses params.

- [ ] **Step 5: Commit**

```bash
git add src/index.ts README.md
git commit -m "feat(calendar): Expose a dedicated calendar_create_todo tool"
```

### Task 3: Docs, push et mise à jour de la PR #90

**Files:**
- Modify: `docs/superpowers/plans/2026-12-10-create-todo-split.md` (ce fichier, coché)
- PR #90 (description via gh)

- [ ] **Step 1: Commit docs**

```bash
git add docs/superpowers/
git commit -m "docs: Add create todo split design and plan"
```

- [ ] **Step 2: Push + PR**

`git push origin feat/calendar-todos` puis `gh pr edit 90 --body-file <nouveau corps>` : la section What remplace la puce « calendar_create_event accepts type: todo » par l'outil dédié `calendar_create_todo` (create_event redevient events-only), le compte de tests et la note d'update inchangé restent exacts.

- [ ] **Step 3: Vérifier les checks**

Run: `gh pr checks 90`
Expected: tous verts.
