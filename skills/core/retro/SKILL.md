---
id: SKILL-CORE-006
name: retro
version: 0.2.0
status: active
description: "Exécuter la rétro d'une demande clôturée : enseignements vérifiés dans lessons/ du harness, évolutions de skills par PR, propagation aux apps et templates."
user-invocable: false
---

# Rétro d'une demande clôturée

Capitaliser sur une demande terminée en suivant la règle COMPOUND : une entrée dans lessons/ uniquement si elle est réutilisable et vérifiée ; une leçon ne devient une règle ou une Skill qu'après revue et ajout d'un test ou exemple pertinent.

## Entrées

- L'issue « rétro » du hub (label rétro), créée automatiquement à la clôture de l'issue maître.
- L'issue maître et ses sous-tickets, les PRs liées et leurs revues.

## Étapes

1. **Collecter** : lire l'issue maître, les sous-tickets, les PRs et les corrections demandées en revue. Distinguer faits et interprétations.
2. **Sélectionner** : retenir uniquement les enseignements réutilisables et vérifiés (cause démontrée, pas d'hypothèse). Une découverte purement spécifique au projet (piège d'un module, choix local) n'est pas une leçon : elle se consigne dans les specs ou décisions du repo projet.
3. **Consigner** : écrire la leçon dans lessons/ du harness (llm-engineering-harness), au format de lessons/index.md : incident ou changement référencé, cause vérifiée, solution, preuve de non-régression.
4. **Améliorer** : si un pattern se répète ou si une Skill aurait évité l'incident, proposer l'évolution de la Skill par PR dans le harness (source de vérité des Skills), jamais en direct sur main.
5. **Propager** : la Skill évoluée est ensuite proposée aux repos apps et templates concernés, par PR, avec référence à la leçon.
6. **Refermer** : mettre à jour le statut du fichier de demande dans le hub (fait), puis clôturer l'issue rétro en référençant les leçons et PRs produites.

## Garde-fous

- Aucune leçon sans preuve de non-régression.
- Aucune leçon spécifique à un seul projet dans lessons/ du harness.
- Aucune modification de Skill sans PR et revue.
- La rétro ne rouvre pas le périmètre de la demande : un nouveau besoin devient une nouvelle demande dans le hub.
