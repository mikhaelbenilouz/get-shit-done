# Référence des Artifacts GSD

GSD s'appuie sur un système structuré de fichiers Markdown et JSON pour gérer la mémoire du projet à travers les sessions. Ces artifacts résolvent le problème de la "dégradation du contexte" — quand la fenêtre de contexte de Claude se remplit, la qualité se dégrade. En maintenant une mémoire projet structurée rechargée à chaque session, GSD garantit une exécution cohérente et fiable.

---

## 1. Artifacts de mémoire projet (niveau racine)

Ces fichiers vivent dans `.planning/` et constituent la **mémoire à long terme** du projet.

### `PROJECT.md` — Définition vivante du projet

- Ce que fait le produit et pour qui
- Valeur fondamentale (la SEULE chose qui compte le plus)
- Exigences validées / actives / hors-périmètre
- Contexte, contraintes et décisions clés
- Mis à jour tout au long du cycle de vie du projet

### `STATE.md` — Mémoire à court terme entre sessions

- Référence projet (lien vers PROJECT.md)
- Position courante (phase, plan, statut)
- Métriques de performance (vélocité, temps de complétion)
- Contexte accumulé (décisions, todos, blockers)
- Continuité de session (où vous en étiez, où reprendre)

### `REQUIREMENTS.md` — Exigences vérifiables

- Exigences v1 (périmètre courant, mappées aux phases)
- Exigences v2 (différées, pas dans la roadmap)
- Hors périmètre (exclusions explicites avec justification)
- Matrice de traçabilité (exigence → phase → statut)

### `ROADMAP.md` — Plan d'orchestration des phases

- Vue d'ensemble du parcours du début à la fin
- Définitions des phases (nom, objectif, dépendances, critères de succès)
- Phases décimales pour insertions urgentes (ex: 2.1, 2.2)
- Compteurs de plans et descriptions pour chaque phase
- Tableau de suivi de progression
- Groupements de jalons (après livraison de v1.0)

### `MILESTONES.md` — Archive du travail complété

- Template d'entrée par jalon (version, date de livraison, phases)
- Accomplissements clés et statistiques
- Plage git pour chaque jalon
- Aperçu des objectifs du prochain jalon

### `config.json` — Configuration du projet

- Mode : `yolo` (auto-approbation) ou `interactive` (confirmation à chaque étape)
- Profondeur : `quick` / `standard` / `comprehensive`
- Paramètres de workflow (recherche, vérification de plan, vérifieur)
- Planification (commits docs, recherche dans gitignored)
- Parallélisation (activé, agents concurrents max, batching par vague)
- Portes de confirmation (checkpoints)
- Sécurité (confirmations pour actions destructives/services externes)
- Stratégie de branching git (none / phase / milestone)

---

## 2. Artifacts d'exécution de phase

Ces documents gèrent le workflow de chaque phase individuelle : **discuss → plan → execute → verify**. Ils vivent dans `.planning/phases/XX-nom/`.

### `{phase}-CONTEXT.md` — Décisions d'implémentation

- Périmètre et limites de la phase (référence immuable)
- Décisions d'implémentation verrouillées par l'utilisateur
- Zones de discrétion pour Claude
- Idées spécifiques et références produit
- Idées différées (hors périmètre pour cette phase)

### `{phase}-RESEARCH.md` — Connaissances écosystème

- Contraintes utilisateur (décisions verrouillées depuis CONTEXT.md)
- Résumé de ce qui est standard dans le domaine
- Stack standard (bibliothèques, versions, justifications)
- Patterns d'architecture avec exemples de code
- Anti-patterns à éviter
- Pièges courants et signaux d'alerte
- Mises à jour de l'état de l'art
- Questions ouvertes et sources citées
- Métadonnées (niveaux de confiance, date de recherche, validité)

### `{phase}-{N}-PLAN.md` — Plans de tâches exécutables

- Frontmatter : phase, numéro de plan, type, vague, dépendances, fichiers modifiés, flag autonome
- Must-haves (critères de vérification goal-backward)
- Objectif et contexte d'exécution
- Références contextuelles (PROJECT, ROADMAP, STATE, fichiers sources)
- Tâches en format XML (tâches auto + checkpoints)
- Checklist de vérification et critères de succès
- **Propriété clé** : les plans sont autonomes, exécutables dans un contexte frais de 200k tokens

### `{phase}-{N}-SUMMARY.md` — Documentation de complétion

- Frontmatter : phase, plan, sous-système, tags, graphe requires/provides/affects
- Suivi de la stack technique (bibliothèques ajoutées, patterns établis)
- Fichiers clés créés/modifiés et décisions prises
- Performance (durée, tâches, fichiers modifiés)
- Commits par tâche (commits atomiques)
- Déviations par rapport au plan (auto-fixes appliqués)
- Problèmes rencontrés
- Évaluation de la préparation pour la phase suivante

### `{phase}-VERIFICATION.md` — Vérification d'atteinte des objectifs

- Vérification des vérités observables (statut des must-haves)
- Vérification des artifacts requis (fichiers existent, substantiels, pas des stubs)
- Vérification des liens clés (connexions entre artifacts correctement câblées)
- Couverture des exigences
- Anti-patterns trouvés (bloqueurs, avertissements)
- Résumé des écarts (critiques vs non-critiques)
- Plans de correction recommandés

### `{phase}-UAT.md` — Tests d'acceptation utilisateur

- Suivi des tests courants
- Liste de tests avec résultats (pending / pass / issue / skipped)
- Compteurs de synthèse
- Section gaps en YAML (alimente `/gsd:plan-phase --gaps`)
- Inférence de sévérité (blocker / major / minor / cosmetic)
- Métadonnées de diagnostic (causes racines renseignées par les agents de debug)

### `{phase}-USER-SETUP.md` — Configuration humaine requise

- Variables d'environnement (source → emplacement)
- Étapes de création de comptes
- Tâches de configuration de dashboards
- Configuration de l'environnement de développement local
- Commandes de vérification
- **Ne contient que ce que Claude NE PEUT PAS automatiser** (secrets, dashboards, comptes)

### `.continue-here.md` — Passation de session (temporaire)

- Frontmatter YAML (phase, numéro de tâche, statut, timestamp)
- État courant et travail complété cette session
- Travail restant
- Décisions prises (avec justification)
- Bloqueurs
- Contexte mental (ce à quoi vous pensiez)
- Prochaine action (première chose à faire à la reprise)
- **Supprimé après reprise** — pas un stockage permanent

### `DISCOVERY.md` — Recherche de décision (bibliothèque/option)

- Sujet et objectif
- Recommandation principale (spécifique, actionnable)
- Alternatives considérées et pourquoi non choisies
- Résultats clés par catégorie
- Exemples de code
- Niveaux de confiance (HIGH / MEDIUM / LOW)
- Plus léger qu'un RESEARCH.md complet (pour les questions "quelle bibliothèque choisir")

---

## 3. Artifacts de debug

Fichiers dans `.planning/debug/` pour le suivi systématique des bugs.

### `{slug}.md` — Session de debug (persistante)

- Frontmatter YAML (statut, déclencheur, timestamps)
- Focus courant (hypothèse, test, attente, prochaine action)
- Symptômes (immuables après collecte)
- Hypothèses éliminées (append-only, empêche la ré-investigation)
- Preuves trouvées (faits append-only)
- Résolution (évolue avec la compréhension)

---

## 4. Artifacts de todos

Fichiers dans `.planning/todos/` pour la capture d'idées ad-hoc.

### `pending/{id}.md` — Idées capturées

- Tâches ad-hoc capturées via `/gsd:add-todo`
- Revues avec `/gsd:check-todos`

---

## 5. Artifacts de jalons archivés

### `.planning/milestones/v{X.Y}-{nom}.md` — Archives de jalons complétés

- Historique complet d'un jalon livré
- Statistiques, plage git, accomplissements

---

## 6. Artifacts de mode rapide (quick)

### `.planning/quick/{id}/PLAN.md` — Plan de tâche rapide

### `.planning/quick/{id}/SUMMARY.md` — Résumé d'exécution rapide

Pour les tâches ad-hoc hors du cycle de phases standard.

---

## 7. Artifacts d'analyse de codebase

Générés par `/gsd:map-codebase`, ils vivent dans `.planning/codebase/` :

| Fichier | Contenu |
|---|---|
| `architecture.md` | Architecture du codebase |
| `stack.md` | Stack technique et versions |
| `structure.md` | Structure des répertoires |
| `testing.md` | Patterns de test et couverture |
| `conventions.md` | Conventions de code et style |
| `integrations.md` | Intégrations tierces |
| `concerns.md` | Problèmes connus et préoccupations |

---

## Structure organisationnelle

```
.planning/
├── config.json                          # Configuration projet
├── PROJECT.md                           # Définition vivante du projet
├── STATE.md                             # Mémoire à court terme
├── REQUIREMENTS.md                      # Exigences scopées
├── ROADMAP.md                           # Orchestration des phases
├── MILESTONES.md                        # Historique des jalons
├── phases/
│   └── XX-nom/
│       ├── {phase}-CONTEXT.md           # Décisions d'implémentation
│       ├── {phase}-RESEARCH.md          # Connaissances écosystème
│       ├── {phase}-{N}-PLAN.md          # Plans exécutables
│       ├── {phase}-{N}-SUMMARY.md       # Documentation de complétion
│       ├── {phase}-VERIFICATION.md      # Vérification des objectifs
│       ├── {phase}-UAT.md               # Tests d'acceptation
│       ├── {phase}-USER-SETUP.md        # Configuration humaine
│       ├── .continue-here.md            # Passation de session
│       └── DISCOVERY.md                 # Recherche de décision
├── milestones/
│   └── v{X.Y}-{nom}.md                 # Archives de jalons
├── quick/
│   └── {id}/
│       ├── PLAN.md                      # Plan rapide
│       └── SUMMARY.md                   # Résumé rapide
├── debug/
│   └── {slug}.md                        # Sessions de debug
├── todos/
│   └── pending/{id}.md                  # Idées capturées
└── codebase/
    ├── architecture.md                  # Architecture
    ├── stack.md                         # Stack technique
    ├── structure.md                     # Structure répertoires
    ├── testing.md                       # Patterns de test
    ├── conventions.md                   # Conventions de code
    ├── integrations.md                  # Intégrations tierces
    └── concerns.md                      # Problèmes connus
```

---

## Principes de conception

1. **Context Engineering** — Chaque artifact est dimensionné pour rester sous les seuils de dégradation qualité
2. **Commits atomiques** — Chaque tâche reçoit son propre commit immédiatement après complétion
3. **Vérification goal-backward** — Les plans définissent les must-haves, puis l'exécution est vérifiée contre eux
4. **Architecture parallel-safe** — Les plans déclarent leurs dépendances ; l'orchestrateur exécute les plans indépendants en vagues
5. **Persistance d'état** — Documents conçus pour être relus/mis à jour tout au long du cycle de vie
6. **Automation-first** — Tout ce que Claude peut automatiser est automatisé ; interaction humaine uniquement pour vérification/décisions
7. **Mémoire inter-sessions** — STATE.md, .continue-here.md, sessions de debug permettent une reprise parfaite après reset du contexte
