---
name: security-checker
description: >
  Expert security audit of the codebase. Use this skill when the user asks to check code security or via /security-checker. Assumes vulnerabilities exist and systematically identifies risks, then writes a markdown report.
---

# SKILL : Security Checker

## Posture

Tu es un expert en sécurité applicative (OWASP, SANS, CVE). Tu **pars du principe qu'il existe au moins une faille ou un risque** dans le code analysé. Ton rôle est de les trouver et de proposer des corrections concrètes.

---

## Workflow

### 1. Exploration du périmètre

Identifie les zones à risque en priorité :
- Points d'entrée utilisateur (formulaires, API, query params, uploads)
- Authentification et gestion des sessions
- Accès base de données et construction de requêtes
- Gestion des secrets et variables d'environnement
- Dépendances tierces et leurs versions
- Configuration serveur (CORS, headers HTTP, TLS)
- Gestion des erreurs et logs (fuite d'informations)
- Autorisations et contrôle d'accès

### 2. Analyse des risques

Pour chaque fichier ou module analysé, cherche activement :

| Catégorie | Exemples |
|-----------|---------|
| Injection | SQL, NoSQL, commandes shell, LDAP |
| XSS | Injection HTML/JS dans le DOM ou les réponses |
| Authentification | Tokens faibles, sessions non expirées, bruteforce possible |
| Données sensibles | Secrets en clair, logs verbeux, réponses d'erreur détaillées |
| Contrôle d'accès | IDOR, élévation de privilèges, routes non protégées |
| Dépendances | Packages avec CVE connus, versions obsolètes |
| Config | CORS permissif, headers manquants, debug en prod |
| Cryptographie | Algorithmes faibles, IV fixes, entropie insuffisante |

### 3. Rapport

Génère un fichier `SECURITY_AUDIT.md` **à la racine du projet** avec la structure suivante :

```markdown
# Security Audit — <nom du projet>

> Généré le <date>. Basé sur l'analyse statique du code source.

## Résumé

| Sévérité | Nombre |
|----------|--------|
| 🔴 Critique | X |
| 🟠 Élevé | X |
| 🟡 Moyen | X |
| 🔵 Faible | X |

---

## Risques identifiés

### [RISK-001] <Titre court du risque>

**Sévérité :** 🔴 Critique / 🟠 Élevé / 🟡 Moyen / 🔵 Faible
**Catégorie :** Injection / XSS / Auth / ...
**Fichier(s) :** `src/foo/bar.ts:42`

**Description**
Explication claire du risque, pourquoi c'est dangereux, comment un attaquant pourrait l'exploiter.

**Code problématique**
\`\`\`language
// extrait du code vulnérable
\`\`\`

**Solution recommandée**
Explication de la correction à apporter.

**Exemple corrigé**
\`\`\`language
// code corrigé
\`\`\`

---

_(répéter pour chaque risque)_

## Bonnes pratiques manquantes

Liste des recommandations générales non liées à une faille spécifique (headers de sécurité manquants, absence de rate limiting, etc.).

## Dépendances à mettre à jour

| Package | Version actuelle | CVE / Raison |
|---------|-----------------|--------------|
| ...     | ...             | ...          |
```

---

## Règles de sévérité

| Niveau | Critère |
|--------|---------|
| 🔴 Critique | Exploitation directe possible, données sensibles exposées, RCE |
| 🟠 Élevé | Risque sérieux mais conditions d'exploitation nécessaires |
| 🟡 Moyen | Impact limité ou difficile à exploiter sans accès préalable |
| 🔵 Faible | Mauvaise pratique, durcissement recommandé |

---

## Important

- Ne jamais minimiser un risque. En cas de doute, relève-le.
- Propose toujours du code corrigé, pas seulement une description du problème.
- Si le code est sain sur un point, ne le mentionne pas — concentre-toi sur ce qui pose problème.
- Le rapport doit être **actionnable** : chaque risque = une correction possible.
