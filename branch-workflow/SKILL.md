---
name: branch-workflow
description: >
  Git branch strategy with master/develop/feature/hotfix workflow, rebase rules, and version tagging. Use this skill when creating branches, merging, or handling a hotfix.
---

# SKILL : Branch Workflow

## Stratégie de branches

```
master     ← production — protégée, merge via PR + review, toujours taggerée (vX.Y.Z)
develop    ← intégration — base de création des feature/*
feature/*  ← nouvelle fonctionnalité  (ex: feature/auth-oauth2)
hotfix/*   ← correction urgente prod  (ex: hotfix/user-null-pointer)
chore/*    ← tâche technique          (ex: chore/update-deps)
```

## Règles

- Jamais de commit direct sur `master` ni sur `develop`
- Toute fonctionnalité passe par une branche `feature/*` créée depuis `develop`
- Toute correction urgente passe par une branche `hotfix/*` créée depuis `master`
- Les branches temporaires sont supprimées après merge
- Chaque merge dans `master` = une version taggerée (`vX.Y.Z`)

---

## feature/*

```bash
# Créer
git checkout develop
git checkout -b feature/nom-court-explicite

# Vérifier les changements non mergés avant merge
git log --oneline develop..feature/nom-court-explicite

# Merger dans develop
git checkout develop
git merge feature/nom-court-explicite
git branch -d feature/nom-court-explicite
git push origin --delete feature/nom-court-explicite
```

---

## hotfix/*

Correction urgente en production.
- Créée depuis `master`
- Mergée dans `master` **ET** dans `develop`
- Supprimée après les deux merges

```bash
# Créer
git checkout master
git checkout -b hotfix/description

# Merger dans master + tag
git checkout master
git merge hotfix/description
git tag vX.Y.Z

# Rapatrier dans develop
git checkout develop
git merge hotfix/description

# Supprimer la branche
git branch -d hotfix/description
git push origin --delete hotfix/description
```

---

## Mise en production (develop → master)

```bash
git checkout master
git merge develop
git tag vX.Y.Z
git push origin master --tags
```

---

## Rebase vs Merge

| Contexte | Règle |
|----------|-------|
| `master`, `develop` | ❌ Jamais de rebase — historique partagé |
| `feature/*` locale | ✅ Rebase autorisé avant merge |
| Rapatrier un hotfix dans `develop` | `merge` ou `cherry-pick` — jamais rebase |

---

## Nommage des branches

```
feature/nom-court-explicite
hotfix/description
hotfix/vX.Y.Z
chore/description
```
 
