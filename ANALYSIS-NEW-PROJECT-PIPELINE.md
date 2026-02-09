# Analyse du Pipeline `new-project` — Injection de Contexte

**Date:** 2026-02-09
**Scope:** Commande `/gsd:new-project` — de l'invocation jusqu'à la complétion

---

## 1. Vue d'ensemble du Pipeline

```
[Utilisateur tape /gsd:new-project]
        │
        ▼
┌─────────────────────────────────────────┐
│  ORCHESTRATEUR (contexte principal)     │
│                                         │
│  Fichiers injectés via @ references:    │
│  • commands/gsd/new-project.md          │
│  • workflows/new-project.md             │
│  • references/questioning.md            │
│  • references/ui-brand.md               │
│  • templates/project.md                 │
│  • templates/requirements.md            │
│                                         │
│  Étapes 1-5: Setup, Questioning, Config │
│  Étape 6: Spawne les sous-agents ──────────┐
│  Étapes 7-9: Requirements, Roadmap, Done│   │
└─────────────────────────────────────────┘   │
                                              │
        ┌─────────────────────────────────────┘
        ▼
┌──────────────────────────────┐  ×4 en parallèle
│  RESEARCHER (sous-agent)     │
│                              │
│  Lit au démarrage:           │
│  • agents/gsd-project-       │
│    researcher.md             │
│  Reçoit en prompt:           │
│  • template recherche ciblé  │
│  (STACK/FEATURES/ARCH/       │
│   PITFALLS)                  │
└──────────┬───────────────────┘
           │ (×4 terminés)
           ▼
┌──────────────────────────────┐
│  SYNTHESIZER (sous-agent)    │
│                              │
│  Lit au démarrage:           │
│  • agents/gsd-research-      │
│    synthesizer.md            │
│  • template SUMMARY.md       │
│  Lit les 4 outputs research  │
└──────────┬───────────────────┘
           │
           ▼ (retour à l'orchestrateur)
┌──────────────────────────────┐
│  ROADMAPPER (sous-agent)     │
│                              │
│  Lit au démarrage:           │
│  • agents/gsd-roadmapper.md  │
│  • templates/roadmap.md      │
│  • templates/state.md        │
│  Reçoit en prompt:           │
│  • PROJECT.md, REQUIREMENTS, │
│    SUMMARY, config.json      │
└──────────────────────────────┘
```

---

## 2. Inventaire Complet — Lignes Injectées par Fichier

### 2.1 Orchestrateur Principal (chargé au lancement de la commande)

| # | Fichier | Lignes | Rôle |
|---|---------|--------|------|
| 1 | `commands/gsd/new-project.md` | 42 | Point d'entrée, metadata, @ references |
| 2 | `workflows/new-project.md` | 958 | Workflow complet 9 étapes avec instructions détaillées |
| 3 | `references/questioning.md` | 141 | Méthodologie de questionnement utilisateur |
| 4 | `references/ui-brand.md` | 160 | Patterns visuels (banners, checkpoints, symboles) |
| 5 | `templates/project.md` | 184 | Template + guidelines + brownfield + evolution |
| 6 | `templates/requirements.md` | 231 | Template + guidelines + evolution + exemple complet |
| **TOTAL ORCHESTRATEUR** | | **1 716** | |

### 2.2 Sous-agents Researcher (×4 en parallèle, chacun reçoit)

| # | Fichier | Lignes | Rôle |
|---|---------|--------|------|
| 7 | `agents/gsd-project-researcher.md` | 618 | Rôle, philosophie, stratégie outils, protocoles vérification, formats output |
| 8a | `templates/research-project/STACK.md` | 120 | Template + guidelines (1 seul par agent) |
| 8b | `templates/research-project/FEATURES.md` | 147 | Template + guidelines (1 seul par agent) |
| 8c | `templates/research-project/ARCHITECTURE.md` | 204 | Template + guidelines (1 seul par agent) |
| 8d | `templates/research-project/PITFALLS.md` | 200 | Template + guidelines (1 seul par agent) |
| **PAR AGENT RESEARCHER** | | **~788** | (618 + ~170 moy. template) |
| **TOTAL 4 RESEARCHERS** | | **3 143** | (618×4 + 120+147+204+200) |

### 2.3 Sous-agent Synthesizer

| # | Fichier | Lignes | Rôle |
|---|---------|--------|------|
| 9 | `agents/gsd-research-synthesizer.md` | 236 | Rôle, flow d'exécution, formats output |
| 10 | `templates/research-project/SUMMARY.md` | 170 | Template + guidelines de synthèse |
| **TOTAL SYNTHESIZER** | | **406** | |

### 2.4 Sous-agent Roadmapper

| # | Fichier | Lignes | Rôle |
|---|---------|--------|------|
| 11 | `agents/gsd-roadmapper.md` | 605 | Rôle, philosophie, goal-backward, coverage, anti-patterns |
| 12 | `templates/roadmap.md` | 202 | Template initial + milestone-grouped + guidelines |
| 13 | `templates/state.md` | 176 | Template + lifecycle + sections + size constraint |
| 14 | `templates/config.json` | 35 | Defaults de configuration |
| **TOTAL ROADMAPPER** | | **1 018** | |

---

## 3. Bilan Global

### Lignes totales injectées dans les contextes agents

| Contexte Agent | Lignes | % du total |
|----------------|--------|------------|
| Orchestrateur principal | 1 716 | 27.2% |
| 4× Researcher agents | 3 143 | 49.9% |
| 1× Synthesizer agent | 406 | 6.4% |
| 1× Roadmapper agent | 1 018 | 16.2% |
| **GRAND TOTAL** | **6 283** | **100%** |

> **Note:** `gsd-tools.js` (4 597 lignes) est *exécuté* via `node`, pas lu dans le contexte. Il n'est pas compté ici.

### Répartition par type de contenu

| Type | Lignes | % | Fichiers |
|------|--------|---|----------|
| **Workflow/Instructions** | 958 | 15.2% | 1 (new-project.md workflow) |
| **Agent Definitions** | 1 459 | 23.2% | 3 (researcher, synthesizer, roadmapper) |
| **Templates** | 1 285 | 20.5% | 7 (project, requirements, roadmap, state, config + 5 research) |
| **Template Guidelines/Evolution** | ~900 | 14.3% | (sections guidelines/evolution dans les templates) |
| **Template Examples** | ~400 | 6.4% | (exemples dans requirements.md, etc.) |
| **References** | 301 | 4.8% | 2 (questioning, ui-brand) |
| **Agent Output Formats** | ~700 | 11.1% | (sections output_formats dans agents) |
| **Command entry** | 42 | 0.7% | 1 (new-project.md command) |
| **Duplications cross-fichier** | ~250 | 4.0% | (estimé — contenu répété) |

---

## 4. Analyse Fichier par Fichier — Résumé + Verdict

### 4.1 `commands/gsd/new-project.md` — 42 lignes
**Ce qu'il fait:** Point d'entrée de la commande. Metadata (nom, description, outils autorisés), @ references vers les fichiers à charger, instruction d'exécuter le workflow.
**Verdict:** **Essentiel, minimal.** Rien à couper.

### 4.2 `workflows/new-project.md` — 958 lignes ⚠️ PLUS GROS FICHIER
**Ce qu'il fait:** Orchestration complète en 9 étapes. Inclut le prompt exact pour spawner chaque sous-agent (×4 researchers, ×1 synthesizer, ×1 roadmapper), les gates de décision, les questions de config, le format des banners.
**Contenu détaillé:**
- Setup/Init: ~50 lignes
- Brownfield detection: ~20 lignes
- Deep questioning: ~50 lignes
- Write PROJECT.md: ~80 lignes
- Config questions: ~130 lignes (2 rounds de questions JSON)
- Research decision + prompts agents: ~200 lignes
- Define requirements: ~150 lignes
- Create roadmap + prompt agent: ~130 lignes
- Completion: ~40 lignes
- Success criteria: ~30 lignes
- Blocs de code inline/banners UI: ~80 lignes

**Problèmes identifiés:**
1. Les prompts complets des sous-agents sont inline (200+ lignes). Ils sont copiés dans la Task() au runtime, donc ils sont comptés **deux fois** dans le contexte — une fois lus dans le workflow, une fois dans le prompt de l'agent.
2. Les blocs de config questions (JSON) pourraient vivre dans un template ou config.
3. Les banners UI sont dupliqués avec `ui-brand.md` (le workflow les réécrit au lieu de juste dire "use banner: QUESTIONING").
4. Le format Markdown des exemples de requirements (checkboxes) dans Steps 4 et 7 duplique partiellement `templates/requirements.md`.

**Verdict:** **Critique mais ~250-300 lignes de fat.** C'est la cible #1 d'optimisation.

### 4.3 `references/questioning.md` — 141 lignes
**Ce qu'il fait:** Guide de questionnement: philosophie, types de questions, utilisation d'AskUserQuestion, checklist de contexte, anti-patterns.
**Verdict:** **Utile, bien structuré.** Pourrait être réduit à ~80 lignes en retirant les exemples détaillés d'AskUserQuestion (l'agent sait déjà faire), mais la valeur ajoutée est réelle pour la qualité du questioning.

### 4.4 `references/ui-brand.md` — 160 lignes
**Ce qu'il fait:** Patterns visuels standardisés: banners de stage, checkpoint boxes, status symbols, progress display, spawning indicators, next up block, error box, tables, anti-patterns.
**Problèmes:**
1. Le workflow `new-project.md` re-copie les banners inline au lieu de référencer ce fichier.
2. La plupart des patterns sont de la "cosmétique" qui n'affecte pas la qualité du résultat.
3. Les checkpoint boxes et error boxes ne sont pas utilisés dans new-project (ce sont d'autres workflows).

**Verdict:** **Faible ROI pour new-project.** ~50 lignes seraient suffisantes (juste stage banners + status symbols). Les 110 lignes restantes servent d'autres workflows.

### 4.5 `templates/project.md` — 184 lignes
**Ce qu'il fait:** Template du PROJECT.md + guidelines détaillées (74→125 = ~50 lignes) + section evolution (~20 lignes) + section brownfield (~25 lignes) + section state_reference (~15 lignes).
**Problèmes:**
1. Les guidelines paraphrasent largement le template lui-même ("Core Value: The single most important thing" — le template dit déjà `[The ONE thing that matters most]`).
2. La section `<evolution>` n'est pas pertinente à la création initiale (c'est pour les mises à jour futures).
3. La section `<state_reference>` est un snippet de 5 lignes pour STATE.md, pas pour PROJECT.md.

**Verdict:** **Template essentiel, guidelines coupables à 50%.** Les ~68 lignes de template suffisent. Les guidelines ajoutent ~65 lignes utiles sur ~115 lignes.

### 4.6 `templates/requirements.md` — 231 lignes ⚠️
**Ce qu'il fait:** Template + guidelines + evolution + **exemple complet de 100 lignes** (CommunityApp avec 18 requirements).
**Problèmes:**
1. L'exemple de 100 lignes (~132-231) est le plus gros morceau. Un LLM de cette capacité n'a pas besoin d'un exemple complet pour comprendre un template de requirements.
2. Les guidelines de ~30 lignes sont essentiellement du reformatage du template.
3. La section `<evolution>` (~20 lignes) concerne les mises à jour post-création.

**Verdict:** **Template essentiel, exemple à supprimer.** -100 lignes faciles.

### 4.7 `templates/config.json` — 35 lignes
**Ce qu'il fait:** Valeurs par défaut de configuration.
**Verdict:** **Essentiel, minimal.** Rien à couper.

### 4.8 `templates/roadmap.md` — 202 lignes
**Ce qu'il fait:** Template initial (104 lignes) + guidelines (28 lignes) + template milestone-grouped (65 lignes).
**Problèmes:**
1. Le template milestone-grouped (lignes 136-202) n'est pertinent qu'après la v1.0, pas à la création initiale.
2. La Phase 2.1 "INSERTED" dans le template initial est un edge case, pas le cas nominal.

**Verdict:** **~70 lignes de trop** pour le contexte new-project. Le template milestone-grouped pourrait être chargé uniquement par la commande `new-milestone`.

### 4.9 `templates/state.md` — 176 lignes
**Ce qu'il fait:** Template (74 lignes) + purpose (~12 lignes) + lifecycle (~25 lignes) + sections détaillées (~50 lignes) + size constraint (~10 lignes).
**Problèmes:**
1. Les sections `<sections>` détaillent chaque section du template — c'est de la paraphrase du template.
2. Le lifecycle détaille le read/write de STATE.md pendant tout le projet — pas pertinent à la création initiale.

**Verdict:** **Template + size_constraint suffisants (~85 lignes).** Les ~90 lignes de documentation lifecycle/sections sont du bruit à la création.

### 4.10 `agents/gsd-project-researcher.md` — 618 lignes ⚠️
**Ce qu'il fait:** Rôle, philosophie de recherche, modes de recherche, stratégie d'outils (Context7, WebFetch, WebSearch), protocole de vérification, **formats output complets** pour 7 types de fichiers (~250 lignes), flow d'exécution, retours structurés, critères de succès.
**Problèmes:**
1. Les **output_formats** de ~250 lignes incluent les formats de STACK, FEATURES, ARCHITECTURE, PITFALLS, COMPARISON, et FEASIBILITY. Or, chaque researcher reçoit déjà son template spécifique via le prompt du workflow. C'est une **double injection**.
2. Les formats COMPARISON et FEASIBILITY (~80 lignes) ne sont jamais utilisés dans le pipeline new-project.
3. La section tool_strategy (~70 lignes) est très détaillée — les instructions Context7/WebSearch pourraient être plus concises.
4. Le verification_protocol (~30 lignes) et la pre-submission checklist reformulent ce qui est déjà dans la philosophie.

**Verdict:** **~300 lignes de trop.** L'agent definition pourrait passer à ~300 lignes en retirant les output_formats dupliqués, les modes inutilisés, et en condensant tool_strategy.

### 4.11 Templates de recherche (STACK/FEATURES/ARCHITECTURE/PITFALLS/SUMMARY) — 841 lignes total
**Ce qu'ils font:** Templates + guidelines pour chaque dimension de recherche.
**Problèmes:**
1. Chaque template est envoyé à **un seul** agent (correct), mais les formats de ces mêmes fichiers sont **aussi** dans `gsd-project-researcher.md` (duplication).
2. Les guidelines de chaque template reformulent ce qui est déjà dans les templates eux-mêmes.

**Verdict:** **Templates essentiels, guidelines élagables à ~50%.** Gain estimé: ~150 lignes.

### 4.12 `agents/gsd-research-synthesizer.md` — 236 lignes
**Ce qu'il fait:** Rôle de synthèse, consumer downstream, flow d'exécution 8 étapes, format output, retours structurés, critères de succès.
**Verdict:** **Assez bien dimensionné.** Pourrait gagner ~40 lignes en condensant les structured_returns (les formats BLOCKED et COMPLETE sont très verbeux pour ce que l'agent doit simplement signaler).

### 4.13 `agents/gsd-roadmapper.md` — 605 lignes ⚠️
**Ce qu'il fait:** Rôle, philosophie (solo dev, anti-enterprise, goal-backward), identification des phases, validation de couverture, formats output, flow d'exécution, retours structurés, anti-patterns, critères de succès.
**Problèmes:**
1. La section `<goal_backward_phases>` (~65 lignes) inclut un exemple de gap resolution qui est utile mais verbeux.
2. La section `<phase_identification>` (~80 lignes) avec les "good phase patterns" est éducative mais un LLM compétent n'en a pas besoin.
3. La section `<coverage_validation>` (~50 lignes) avec l'exemple d'orphaned requirements est sur-détaillée.
4. Les `<anti_patterns>` (~30 lignes) reformulent la philosophie en négatif.
5. Les `<structured_returns>` (~100 lignes) sont très verbeux (3 formats: CREATED, REVISED, BLOCKED).

**Verdict:** **~200 lignes de trop.** Pourrait passer à ~400 lignes.

---

## 5. Duplications Inter-Fichiers Identifiées

| Duplication | Où | Lignes gaspillées (estimé) |
|-------------|-----|---------------------------|
| Banners UI recopiés dans workflow au lieu de référencer ui-brand.md | workflow ↔ ui-brand | ~30 |
| Output formats researcher = templates de recherche | researcher agent ↔ templates | ~250 |
| Guidelines templates = paraphrase des templates | chaque template | ~150 |
| Prompts agents inline dans workflow | workflow ↔ agents | ~50 (métadata) |
| Requirements format/exemple dans workflow + template | workflow ↔ requirements.md | ~40 |
| Anti-patterns = philosophie en négatif | roadmapper philosophy ↔ anti-patterns | ~25 |
| **TOTAL DUPLICATIONS** | | **~545** |

---

## 6. Estimation Version Minimale

### Version actuelle: 6 283 lignes

### Version optimisée (recommandée): ~4 100 lignes (-35%)

| Fichier | Actuel | Optimisé | Gain | Action |
|---------|--------|----------|------|--------|
| `new-project.md` (cmd) | 42 | 42 | 0 | Garder tel quel |
| `new-project.md` (workflow) | 958 | 700 | -258 | Retirer banners inline, compacter prompts agents, externaliser config questions |
| `questioning.md` | 141 | 90 | -51 | Retirer exemples AskUserQuestion détaillés |
| `ui-brand.md` | 160 | 60 | -100 | Ne charger que stage banners + status symbols pour new-project |
| `project.md` | 184 | 100 | -84 | Retirer evolution, state_reference, condenser guidelines |
| `requirements.md` | 231 | 80 | -151 | Retirer l'exemple complet (100 lignes), condenser guidelines/evolution |
| `config.json` | 35 | 35 | 0 | Garder tel quel |
| `roadmap.md` | 202 | 130 | -72 | Retirer template milestone-grouped (post-v1 uniquement) |
| `state.md` | 176 | 85 | -91 | Garder template + size_constraint, retirer lifecycle/sections détaillées |
| `gsd-project-researcher.md` | 618 | 320 | -298 | Retirer output_formats (dupliqués des templates), retirer COMPARISON/FEASIBILITY, condenser tool_strategy |
| Research templates (×5) | 841 | 650 | -191 | Condenser guidelines de ~50% |
| `gsd-research-synthesizer.md` | 236 | 190 | -46 | Condenser structured_returns |
| `gsd-roadmapper.md` | 605 | 400 | -205 | Condenser examples, retirer anti-patterns dupliqués, simplifier structured_returns |
| **TOTAL** | **6 283** | **~4 082** | **-2 201** | **-35%** |

### Version minimale agressive: ~2 800 lignes (-55%)

En plus de l'optimisé:

| Action supplémentaire | Gain |
|------------------------|------|
| Fusionner ui-brand dans workflow (juste les 3 patterns utilisés) | -60 (supprimer fichier) |
| Retirer toutes les guidelines des templates (le LLM comprend les templates) | -400 |
| Retirer les structured_returns des agents (juste dire "return summary") | -200 |
| Retirer les success_criteria des agents (le workflow gère la validation) | -100 |
| Condenser workflow à l'essentiel (retirer brownfield, auto-mode détails) | -150 |
| Fusionner researcher philosophy + tool_strategy en ~50 lignes | -100 |
| Retirer questioning.md (intégrer 20 lignes de tips dans workflow) | -120 |
| **TOTAL SUPPLÉMENTAIRE** | **-1 130** |
| **GRAND TOTAL VERSION MINIMALE** | **~2 800 lignes** |

---

## 7. Matrice Coût/Bénéfice des Optimisations

| Priorité | Optimisation | Lignes gagnées | Risque qualité | Difficulté |
|----------|-------------|----------------|----------------|------------|
| 🔴 P0 | Retirer output_formats dupliqués du researcher | -250 | **Aucun** (templates déjà fournis) | Facile |
| 🔴 P0 | Retirer l'exemple complet de requirements.md | -100 | **Aucun** (le template suffit) | Facile |
| 🟠 P1 | Retirer template milestone-grouped de roadmap.md | -70 | **Aucun** (pas pertinent à la création) | Facile |
| 🟠 P1 | Condenser lifecycle/sections dans state.md | -90 | **Faible** (template auto-explicatif) | Facile |
| 🟠 P1 | Condenser guidelines templates (~50%) | -150 | **Faible** (LLM comprend les templates) | Moyen |
| 🟡 P2 | Retirer COMPARISON/FEASIBILITY du researcher | -80 | **Aucun** (pas utilisé dans new-project) | Facile |
| 🟡 P2 | Condenser anti-patterns dupliqués dans roadmapper | -30 | **Faible** | Facile |
| 🟡 P2 | Réduire ui-brand.md chargé (ne pas charger le complet) | -100 | **Moyen** (certains patterns utilisés par d'autres workflows) |  Moyen |
| 🟢 P3 | Condenser structured_returns agents | -200 | **Moyen** (format retour peut dégrader) | Moyen |
| 🟢 P3 | Condenser workflow prompts agents | -100 | **Moyen** (les prompts riches améliorent la qualité) | Moyen |
| 🔵 P4 | Retirer questioning.md (intégrer tips dans workflow) | -120 | **Élevé** (perte de la méthodologie structurée) | Difficile |

---

## 8. Estimation d'Efficacité Comparée

| Version | Lignes | Tokens estimés* | Qualité attendue | Coût relatif |
|---------|--------|-----------------|------------------|-------------|
| **Actuelle** | 6 283 | ~18 000 | Excellente | 1.0× |
| **Optimisée P0+P1** | ~4 600 | ~13 000 | Excellente (identique) | 0.73× |
| **Optimisée P0-P2** | ~4 100 | ~11 700 | Très bonne (99%) | 0.65× |
| **Minimale agressive** | ~2 800 | ~8 000 | Bonne (90-95%) | 0.44× |

\* Estimation: ~2.85 tokens/ligne en moyenne pour du Markdown structuré

### Analyse

1. **P0+P1 (-27%)**: Gain gratuit. Aucune perte de qualité. Ce sont des duplications et du contenu non pertinent au contexte de création.

2. **P0-P2 (-35%)**: Quasi-gratuit. Le LLM Opus/Sonnet n'a pas besoin de guidelines qui paraphrasent un template, ni d'exemples complets pour comprendre un format simple.

3. **Minimale (-55%)**: Des compromis réels. Retirer `questioning.md` risque de dégrader la qualité du questioning (c'est le fichier le plus "haute valeur par ligne"). Retirer les structured_returns risque des formats de retour inconsistants.

---

## 9. Recommandations Prioritaires

### Faire immédiatement (P0 — 0 risque, ~350 lignes)

1. **`gsd-project-researcher.md`**: Supprimer la section `<output_formats>` (lignes 168-493). Les templates de recherche sont déjà envoyés individuellement à chaque agent via le prompt du workflow.

2. **`templates/requirements.md`**: Supprimer la section `<example>` (lignes 132-231). Un LLM de ce calibre n'a pas besoin d'un exemple de 100 lignes pour comprendre un template de checkboxes avec REQ-IDs.

### Faire rapidement (P1 — risque faible, ~310 lignes)

3. **`templates/roadmap.md`**: Supprimer "Milestone-Grouped Roadmap" (lignes 136-202). Ce format est pour après la v1.0, pas pour la création initiale.

4. **`templates/state.md`**: Condenser en gardant le template + `<size_constraint>`. Supprimer `<lifecycle>`, `<sections>` détaillées.

5. **Condenser les guidelines dans tous les templates**: Garder 2-3 lignes de guidance critique, supprimer les paraphrases.

### Considérer (P2-P3 — compromis à peser)

6. **`ui-brand.md`**: Explorer un mécanisme de chargement conditionnel (ne charger que les patterns pertinents au workflow en cours).

7. **`workflows/new-project.md`**: Factoriser les prompts agents — au lieu de copier le prompt complet inline, référencer les paramètres variables et laisser l'agent definition porter les instructions fixes.

8. **Structured returns des agents**: Réduire à un format minimal (le workflow sait déjà quoi attendre).

---

## 10. Note Architecturale

Le design actuel suit un pattern de **"context engineering maximaliste"** : tout est explicite, rien n'est laissé à l'inférence du LLM. C'est un choix valide pour garantir la fiabilité, mais il a un coût en tokens.

Le principal levier d'optimisation n'est pas de "couper du contenu utile" mais de **supprimer les duplications** (output_formats du researcher vs templates, guidelines vs templates, exemples non nécessaires pour un LLM compétent).

Avec les P0+P1, on économise ~660 lignes (~1 900 tokens) sans aucune perte de qualité — c'est du pur gaspillage actuellement.

---

*Rapport généré par analyse statique du pipeline. Les estimations de tokens sont approximatives.*
