# ADR-46 — Sécurisation du dépôt et des flux de contribution

**Date** : 2026-12-31
**Statut** : acceptée

**Contexte.** Le 29 décembre 2026, la PR #16 a fusionné par erreur la branche `databricks` dans `main`. La PR #18 a annulé cette fusion par revert : `main` reste la version Snowflake, identifiée par le tag `v1.0-snowflake`, et la migration se poursuit sur `databricks`.

Les protections de branche réduisent le risque de fusion accidentelle, mais elles ne suffisent pas contre un acteur disposant d'un droit de contournement administrateur. Lors du test isolé de protection, la PR #17 vers `test-protection` a d'abord été refusée par la politique de branche, puis a pu être fusionnée avec `gh pr merge --merge --admin`. L'identité GitHub utilisée par l'assistant disposait donc de cette capacité.

**Décision.**

- Geler `main` sur Snowflake. La branche conserve la version 1 et le tag `v1.0-snowflake`. La migration Databricks se développe sur `databricks`; les PR de migration ne ciblent pas `main`.
- Protéger `databricks`. Les changements passent par une pull request; `dbt-parse` et `gitleaks-history` doivent être des statuts requis et une approbation est requise. Ajouter `gitleaks-history` aux statuts requis du ruleset GitHub; cette configuration n'est pas modifiable dans le dépôt. Les règles de branche interdisent aussi la suppression et les mises à jour non fast-forward.
- Protéger toutes les branches contre la suppression et les force-push. Les branches d'intégration, notamment `databricks`, ajoutent les exigences de pull request, CI et approbation adaptées.
- Activer Secret Protection et Push protection pour détecter et bloquer les secrets pris en charge avant qu'ils n'atteignent le dépôt.
- Exécuter Gitleaks en CI sur l'historique complet et toutes les références, sans transmettre au job les secrets Databricks. Épingler les actions GitHub sur des SHA complets et noter la version et la source du SHA.
- Activer CodeQL pour l'analyse du code pris en charge et Dependabot pour signaler les dépendances vulnérables et proposer leurs mises à jour.
- Exiger une approbation pour l'environnement `prod` avant tout déploiement de production.
- Encadrer les actions de l'assistant de code avec `.github/copilot-instructions.md`, notamment l'interdiction d'utiliser un mécanisme de contournement administrateur.
- Ne pas considérer ces protections comme une barrière contre un administrateur ou un acteur autorisé à les contourner. Le test de la PR #17 montre qu'un appel avec `--admin` peut contourner la politique de branche.

**Conséquences.** Les PR vers `databricks` peuvent être bloquées tant que les contrôles requis ou l'approbation ne sont pas obtenus. Le scan complet peut révéler des secrets historiques; un secret détecté doit être révoqué ou renouvelé, car le supprimer dans un nouveau commit ne le rend pas sûr. L'épinglage SHA rend les versions d'actions déterministes; Dependabot ou une revue périodique doit suivre leurs mises à jour.

Les protections Secret Protection, Push protection, CodeQL et Dependabot doivent aussi être activées dans les paramètres GitHub; elles ne sont pas établies uniquement par les fichiers versionnés. L'environnement GitHub `prod` doit conserver une règle de revue requise.

**Limites.** Un administrateur ou un acteur autorisé à contourner les règles peut toujours choisir de les ignorer. Les règles de dépôt et les instructions de l'assistant ne remplacent pas le moindre privilège sur les comptes et jetons. Le ruleset général empêche suppression et force-push, mais n'impose pas à lui seul une PR sur chaque branche. Une approbation de production par une seule personne ne garantit pas la séparation des tâches si cette personne peut aussi lancer le déploiement. Gitleaks détecte des traces de secrets, mais ne les révoque pas; les faux positifs doivent être examinés sans exposer les valeurs détectées.
