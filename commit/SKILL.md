---
name: conventional-commits
description: >
  Conventional Commits standard for commit messages. Use this skill when writing a commit message or explaining commit conventions.
---

# SKILL : Conventional Commits

## Format
```
[type](scope): description courte

[corps optionnel]

[footer optionnel — ex: BREAKING CHANGE, Closes #42]
```

## Types
| Type       | Usage                                          |
|------------|------------------------------------------------|
| `feat`     | Nouvelle fonctionnalité                        |
| `fix`      | Correction de bug                              |
| `chore`    | Tâche technique (deps, config, ci)             |
| `docs`     | Documentation uniquement                       |
| `refactor` | Refactoring sans changement fonctionnel        |
| `test`     | Ajout / modification de tests                  |
| `style`    | Formatage, lint (pas de logique)               |
| `ci`       | Pipeline CI/CD                                 |
| `perf`     | Amélioration de performance                    |
| `revert`   | Annulation d'un commit précédent               |

## Exemples
```
feat(auth): add OAuth2 login with Google
fix(users): handle null pointer on findById
chore(deps): upgrade prisma to 5.10
docs(readme): add docker setup instructions
refactor(services): extract validation logic to utils
test(users): add unit tests for UserService.create
```

## Note : type `fix` vs branche `hotfix/*`

| Élément | Usage |
|---------|-------|
| Type de commit `fix:` | Message de commit standard — correction de bug dans toute branche |
| Branche `hotfix/*` | Branche dédiée aux corrections urgentes en **production**, créée depuis `master` |

```bash
# Exemple complet d'un hotfix
git checkout master
git checkout -b hotfix/user-null-pointer
# ... corriger le bug ...
git commit -m "fix(users): handle null pointer on findById"
git checkout master && git merge hotfix/user-null-pointer && git tag v1.0.1
git checkout develop && git merge hotfix/user-null-pointer
git branch -d hotfix/user-null-pointer
```
 
