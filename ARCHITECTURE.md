# Analyse Technique de l'Architecture Rowboat

## Vue d'ensemble

Rowboat est un **assistant AI local-first** pour le travail quotidien. L'application Electron (`apps/x`) est le produit principal : un "coworker IA" qui accumule de la mémoire à partir des emails, réunions et notes de l'utilisateur, et qui utilise cette mémoire pour accomplir des tâches (rédiger des emails, préparer des réunions, suivre des projets).

L'architecture repose sur **trois piliers** :
1. **Consolidation des données** — Sync depuis Gmail, Calendar, Fireflies, Granola → fichiers Markdown bruts
2. **Knowledge Graph** — Un agent IA transforme ces fichiers bruts en notes structurées Markdown (style Obsidian)
3. **Agent Copilot** — L'agent conversationnel qui utilise ce knowledge graph pour répondre aux utilisateurs

---

## 1. Pipeline de Consolidation des Données → Markdown

### 1.1 Sources de données et synchronisation

Quatre sources alimentent le système, chacune avec un service de sync indépendant :

| Source | Service | Dossier de sortie | Intervalle |
|--------|---------|-------------------|------------|
| Gmail | `sync_gmail.ts` | `~/.rowboat/gmail_sync/` | 5 min |
| Google Calendar | `sync_calendar.ts` | `~/.rowboat/calendar_sync/` | 5 min |
| Fireflies (transcriptions) | `sync_fireflies.ts` | `~/.rowboat/fireflies_transcripts/` | 5 min |
| Granola (notes de réunion) | `granola/sync.ts` | `~/.rowboat/granola_notes/` | 5 min |
| Voice Memos (UI) | Direct | `~/.rowboat/knowledge/Voice Memos/` | — |

**Chaque service produit des fichiers Markdown bruts** contenant les données sources. Par exemple, `sync_gmail.ts` :
- Se connecte via OAuth2 à l'API Gmail
- Récupère les threads email (full sync initial + partial sync incrémental via `historyId`)
- Convertit HTML → Markdown (via `node-html-markdown`)
- Génère un fichier `.md` par thread dans `gmail_sync/` avec le format :

```markdown
# Subject du thread
**Thread ID:** xxx
**Message Count:** N

---

### From: sender@email.com
**Date:** ...

Contenu du message en markdown...

---
```

**Point clé** : Ces fichiers sont des **données brutes intermédiaires**. Ils ne sont pas directement le knowledge graph — ils servent de matière première pour l'étape suivante.

### 1.2 Le Graph Builder — Transformation en Knowledge Graph

Le composant central est `build_graph.ts`, un service qui tourne en boucle toutes les **30 secondes** et :

1. **Scanne les dossiers sources** (`gmail_sync/`, `fireflies_transcripts/`, `granola_notes/`, `knowledge/Voice Memos/`)
2. **Détecte les fichiers nouveaux/modifiés** via un état persisté (`graph_state.json` qui track les fichiers déjà traités par hash)
3. **Construit un index du knowledge graph existant** avant chaque batch
4. **Lance un agent IA ("note_creation")** avec les fichiers à traiter

Le flux complet :

```
Sources brutes (.md)
       ↓
  [getFilesToProcess] — Détecte les nouveaux fichiers
       ↓
  [buildKnowledgeIndex] — Scanne knowledge/ et extrait métadonnées de chaque note
       ↓
  [formatIndexForPrompt] — Formate l'index en tableau Markdown pour le prompt
       ↓
  [createNotesFromBatch] — Crée un Run avec l'agent "note_creation"
       ↓
  Agent IA (LLM) — Lit les sources, extrait entités, crée/met à jour les notes
       ↓
  knowledge/People/*.md, Organizations/*.md, Projects/*.md, Topics/*.md
       ↓
  [commitAll] — Commit Git des changements dans knowledge/
```

### 1.3 L'Agent Note Creation — Le cœur de l'extraction

L'agent `note_creation` est défini dans `note_creation_high.ts` (et variantes `_medium.ts`, `_low.ts` selon le niveau de "strictness"). C'est un **agent IA avec des outils** qui fonctionne comme un véritable agent autonome :

**Configuration** (frontmatter YAML) :
- Modèle : `gpt-5.2`
- Outils : `workspace-writeFile`, `workspace-readFile`, `workspace-edit`, `workspace-readdir`, `workspace-mkdir`, `workspace-grep`, `workspace-glob`

**Instructions** (le prompt système) :
- Rôle : "You are a memory agent"
- Règle fondamentale : **"Meetings and voice memos create notes. Emails enrich them."**
- L'agent doit :
  1. Déterminer le type de source (meeting vs email)
  2. Évaluer si la source vaut la peine d'être traitée
  3. Chercher les notes existantes liées
  4. Résoudre les entités vers des noms canoniques
  5. Extraire les décisions, engagements, faits clés
  6. Détecter les changements d'état (mises à jour de statut, résolutions)
  7. Créer/mettre à jour les notes

**Format des notes produites** — Structure Obsidian avec backlinks :

```markdown
# Sarah Chen

**Role:** VP Engineering
**Organization:** [[Acme Corp]]
**Email:** sarah@acme.com
**Aliases:** Sarah

## Key Context
- Leads the platform migration project
- Reports to [[John Smith]]

## Activity Log
### 2024-03-08 — Meeting: Q1 Planning
- Committed to delivering Phase 1 by April
- Raised concerns about timeline for [[Project Atlas]]

## Open Items
- [ ] Send updated roadmap
- [x] Review security audit (resolved 2024-03-05)
```

### 1.4 Le Knowledge Index — Catalogue pour la résolution d'entités

`knowledge_index.ts` construit un **index structuré** en scannant récursivement `knowledge/` :

- Parse chaque fichier `.md` et extrait : titre (H1), Email, Aliases, Organization, Role, Domain, Status, Keywords
- Classifie par dossier : `People/`, `Organizations/`, `Projects/`, `Topics/`
- Formate en **tableaux Markdown** injectés dans le prompt de l'agent note_creation

Cet index évite que l'agent n'ait à faire des `grep` coûteux pour chaque résolution d'entité.

### 1.5 Versionnement Git

`version_history.ts` utilise **isomorphic-git** pour versionner le knowledge graph :

- Repo Git initialisé dans `~/.rowboat/knowledge/.git`
- Chaque batch traité par le graph builder → `commitAll('Knowledge update', 'Rowboat')`
- Modifications manuelles par l'utilisateur → `commitAll('...', 'You')`
- Historique par fichier (`getFileHistory`) pour voir l'évolution d'une note
- Restauration possible (`restoreFile`) vers une version antérieure
- Mutex promise-based pour sérialiser les commits et éviter la corruption de l'index Git

---

## 2. Comment le Copilot Utilise le Knowledge Graph

### 2.1 Le System Prompt du Copilot

Le fichier `instructions.ts` définit un prompt système de ~225 lignes qui inclut :

1. **Identité** : "You are Rowboat Copilot - an AI assistant for everyday work"
2. **Règles d'accès au knowledge graph** :
   - **CRITIQUE** : "When the user mentions ANY person, organization, project, or topic by name, you MUST look them up in the knowledge base FIRST"
   - Toujours utiliser le préfixe `knowledge/` dans les chemins
   - Utiliser `workspace-grep`, `workspace-readFile`, `workspace-readdir`
3. **Catalogue de Skills** (injecté dynamiquement) :
   - `draft-emails` — Rédaction d'emails avec contexte knowledge graph
   - `meeting-prep` — Préparation de réunions
   - `create-presentations` — Slides PDF
   - `doc-collab` — Collaboration documentaire
   - `slack` — Intégration Slack
   - `web-search` — Recherche web
   - Etc.
4. **Contexte runtime** (OS, shell, date courante)

### 2.2 Flux d'utilisation typique

Quand un utilisateur dit "Draft a follow-up email to Monica" :

```
1. Copilot reçoit le message
2. → workspace-grep({ pattern: "Monica", path: "knowledge/" })
3. → Trouve knowledge/People/Monica Lee.md
4. → workspace-readFile("knowledge/People/Monica Lee.md")
5. → Lit : Role, Organization, Activity Log, Open Items, historique des interactions
6. → Charge le skill "draft-emails" via loadSkill
7. → Rédige l'email avec le contexte complet (dernière réunion, engagements en cours, etc.)
```

### 2.3 Outils Builtin

Le Copilot dispose de **40+ outils** définis dans `builtin-tools.ts` :

| Catégorie | Outils |
|-----------|--------|
| Fichiers workspace | `readFile`, `writeFile`, `edit`, `remove`, `mkdir`, `rename`, `copy` |
| Recherche | `grep`, `glob`, `readdir`, `exists`, `stat` |
| Parsing documents | `parseFile` (PDF, Excel, CSV), `LLMParse` (multimodal) |
| Shell | `executeCommand` (avec approval flow) |
| MCP | `addMcpServer`, `listMcpServers`, `listMcpTools`, `executeMcpTool` |
| Skills | `loadSkill` |
| Slack | `checkConnection`, `listAvailableTools`, `executeAction` |
| Web | `web-search`, `research-search` |
| Interaction | `ask-human` |

---

## 3. Le Mécanisme d'Agent

### 3.1 Architecture Event-Sourced

Le système utilise un pattern **Event Sourcing** :

- Chaque conversation est un **Run** avec un log d'événements immuable
- Les événements sont persistés en **JSONL** dans `~/.rowboat/runs/*.jsonl`
- L'état de l'agent est **reconstruit** à chaque itération en rejouant tous les événements

Types d'événements (`runs.ts`) :
- `run-start`, `run-processing-start`, `run-processing-end`, `run-stopped`
- `message` (user, assistant, tool, system)
- `tool-invocation`, `tool-result`
- `tool-permission-request`, `tool-permission-response`
- `ask-human-request`, `ask-human-response`
- `llm-stream-event` (reasoning, text-delta, tool-call, etc.)
- `error`

### 3.2 La Boucle d'Agent (Agent Loop)

Le runtime est dans `runtime.ts`. La boucle principale fonctionne ainsi :

```
trigger(runId)
  ├── Acquiert un lock sur le run
  ├── Publie "run-processing-start"
  └── BOUCLE while(true):
        ├── 1. Reconstruit l'état depuis le log (AgentState.ingest)
        ├── 2. Exécute les tool calls en attente
        │     ├── Si ask-human → émet ask-human-request, BLOQUE
        │     ├── Si permission requise → émet tool-permission-request, BLOQUE
        │     ├── Si sub-agent → appel récursif streamAgent() (subflow)
        │     └── Sinon → execTool(), collecte résultat
        ├── 3. Vérifie les messages en queue (user messages)
        ├── 4. Si dernier message = assistant sans tools → SORTIE
        └── 5. Appelle le LLM via streamText()
              ├── System prompt + messages + tools
              ├── Streaming token par token
              └── Émet des RunEvents pour chaque chunk
```

### 3.3 Appel au LLM (`streamLlm`)

```typescript
const { fullStream } = streamText({
    model: languageModel,          // Provider configuré (OpenAI, Anthropic, Google, Ollama...)
    messages: convertedMessages,   // Historique converti au format Vercel AI SDK
    system: instructions,          // System prompt du copilot
    tools: builtinAndMcpTools,     // Tous les outils mappés en Tool objects
    stopWhen: stepCountIs(1),      // S'arrête après un step (l'agent loop gère l'itération)
    abortSignal: signal,           // Pour l'annulation
});
```

**Point clé** : `stopWhen: stepCountIs(1)` — Le LLM ne fait qu'**un seul step** par appel. C'est l'agent loop qui décide de rappeler le LLM si des tool calls doivent être exécutés. Cela permet :
- D'intercaler l'exécution des tools entre les appels LLM
- De gérer les permissions et les demandes humaines
- De persister l'état entre chaque step

### 3.4 Résolution et Chargement des Agents

`runtime.ts` (lignes 313-358) charge les agents depuis deux sources :

1. **Agents builtin** :
   - `"copilot"` → `CopilotAgent` (le Rowboat Copilot avec ses instructions)
   - `"note_creation"` → L'agent de création de notes (avec variantes de strictness)

2. **Agents custom** :
   - Chargés depuis `~/.rowboat/agents/*.md`
   - Format : fichier Markdown avec frontmatter YAML optionnel (modèle, outils)
   - Le corps du fichier = les instructions de l'agent

### 3.5 Subflows — Composition d'Agents

Quand un agent appelle un outil de type `"agent"` :
- Un nouveau `AgentState` est créé comme subflow
- `streamAgent()` est appelé récursivement
- Le message utilisateur est passé au sous-agent
- Les événements du subflow sont tagués avec `subflow: [toolCallId, ...]`
- La réponse finale du sous-agent est retournée comme résultat d'outil

### 3.6 Sécurité et Permissions

```
Commande shell demandée
       ↓
  [isBlocked] — Vérifie la security allowlist (~/.rowboat/config/security.json)
       ↓
  Si dans l'allowlist → exécution directe
  Si pas dans l'allowlist → émet tool-permission-request
       ↓
  L'UI affiche une demande d'approbation
       ↓
  L'utilisateur choisit : once | session | always
       ↓
  "always" → ajouté à security.json pour les prochaines fois
```

### 3.7 Skill System — Instructions Modulaires

Les Skills sont des **paquets d'instructions** chargés à la demande :

1. Le system prompt contient un **catalogue** listant tous les skills disponibles
2. Quand une tâche correspond, l'agent appelle `loadSkill("draft-emails")`
3. Le skill retourne une guidance markdown détaillée
4. L'agent suit ces instructions spécialisées

11 skills définis : `create-presentations`, `doc-collab`, `draft-emails`, `meeting-prep`, `organize-files`, `slack`, `background-agents`, `builtin-tools`, `mcp-integration`, `web-search`, `deletion-guardrails`.

### 3.8 MCP (Model Context Protocol)

Le système MCP permet d'étendre les capacités de l'agent avec des serveurs externes :

- **Configuration** : `~/.rowboat/config/mcp.json`
- **Types** : STDIO (process local) ou HTTP/SSE (serveur distant)
- **Lazy connection** : connexion au premier appel
- **Outils** : `listMcpServers` → `listMcpTools(server)` → `executeMcpTool(server, tool, input)`

---

## 4. Diagramme de Flux Complet

```
┌─────────────────────────────────────────────────────────────────┐
│                    SOURCES EXTERNES                             │
│   Gmail API   Calendar API   Fireflies API   Granola   UI      │
└──────┬────────────┬──────────────┬────────────┬────────┬────────┘
       │            │              │            │        │
       ▼            ▼              ▼            ▼        ▼
┌──────────────────────────────────────────────────────────────────┐
│              SYNC SERVICES (boucles indépendantes)               │
│  sync_gmail  sync_calendar  sync_fireflies  granola/sync  UI    │
│  → .md brut   → .md brut    → .md brut     → .md brut  → .md   │
└──────┬────────────┬──────────────┬────────────┬────────┬────────┘
       │            │              │            │        │
       ▼            ▼              ▼            ▼        ▼
┌──────────────────────────────────────────────────────────────────┐
│        ~/.rowboat/ (fichiers Markdown bruts intermédiaires)       │
│  gmail_sync/   calendar_sync/   fireflies_transcripts/           │
│  granola_notes/   knowledge/Voice Memos/                         │
└──────────────────────────┬───────────────────────────────────────┘
                           │ toutes les 30s
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│                   GRAPH BUILDER SERVICE                          │
│  1. Détecte nouveaux fichiers (graph_state.json)                 │
│  2. Construit index knowledge existant                           │
│  3. Lance agent "note_creation" par batch de 10 fichiers         │
│  4. Commit Git après chaque batch                                │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│              AGENT "note_creation" (LLM + outils)                │
│  • Reçoit fichiers sources + index knowledge                     │
│  • Extrait entités (personnes, orgs, projets, topics)            │
│  • Crée/met à jour notes Markdown structurées                    │
│  • Utilise workspace-writeFile / workspace-edit                  │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│            KNOWLEDGE GRAPH (~/.rowboat/knowledge/)               │
│  People/Sarah Chen.md          ← Notes structurées Obsidian     │
│  Organizations/Acme Corp.md    ← Avec backlinks [[...]]         │
│  Projects/Project Atlas.md     ← Versionnées par Git             │
│  Topics/Security Audit.md      ← Index parseable                │
│  .git/                         ← Historique complet              │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│                    AGENT COPILOT                                 │
│  System Prompt:                                                  │
│   • Identité Rowboat Copilot                                     │
│   • Règles d'accès knowledge graph (MUST lookup first)           │
│   • Catalogue de skills                                          │
│   • Outils builtin (40+)                                         │
│   • Contexte runtime (OS, date)                                  │
│                                                                  │
│  Agent Loop (Event-Sourced):                                     │
│   1. Reconstruit état depuis log                                 │
│   2. Exécute tools en attente                                    │
│   3. Appelle LLM (streamText, 1 step)                            │
│   4. Itère jusqu'à réponse finale                                │
│                                                                  │
│  Providers: OpenAI | Anthropic | Google | Ollama | OpenRouter     │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│                    ELECTRON UI (React)                            │
│  IPC typé Zod ← Preload bridge → Main Process                   │
│  Streaming temps réel des réponses                               │
│  Permissions, file cards, tool execution UI                      │
└──────────────────────────────────────────────────────────────────┘
```

---

## 5. Points d'Architecture Remarquables

### Local-First
Toutes les données restent sur la machine de l'utilisateur. Aucun cloud requis. L'utilisateur peut même utiliser Ollama pour un fonctionnement 100% local.

### Agent-as-a-Service interne
Le graph builder utilise **le même système d'agent** que le copilot (mêmes `createRun`, `createMessage`, `bus.subscribe`). L'agent note_creation est un agent IA complet avec des outils, pas un simple pipeline de traitement.

### Markdown comme format universel
Tout est en Markdown : données sources, knowledge graph, instructions d'agent, skills. Cela permet :
- Interopérabilité avec Obsidian
- Lisibilité humaine
- Facilité de parsing par les LLMs

### Event Sourcing
Le log d'événements immuable permet la reconstruction de l'état, la reprise après crash, et l'inspection/debug des conversations.

### Step-by-step LLM execution
Le `stopWhen: stepCountIs(1)` force le LLM à ne faire qu'un step à la fois, donnant au runtime le contrôle complet sur l'exécution des outils, les permissions, et l'état.
