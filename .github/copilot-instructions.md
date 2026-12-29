# Règles de travail pour ce dépôt

## Git : aucune action sur le dépôt distant sans accord explicite
- Ne jamais lancer git push, git pull, git fetch, git merge ou git rebase sans que l'utilisateur l'ait demandé explicitement dans le message en cours (« tu peux pousser », « tu peux récupérer »).
- Ne jamais fusionner une pull request : pas de gh pr merge, pas de fusion vers main ou databricks. Les fusions sont faites uniquement par l'utilisateur, depuis l'interface GitHub.
- Ne jamais utiliser l'option --admin, ni aucune option qui contourne les règles de protection des branches.
- Force push interdit dans tous les cas.
- Toujours ouvrir les pull requests avec une base explicite : --base databricks. Jamais de pull request vers main.
- Ne jamais créer, supprimer ou renommer une branche sans accord.

## Commits
- Toujours montrer le diff et attendre l'accord avant de committer.
- Indexer uniquement les fichiers du ticket en cours, jamais git add . ni git add -A.
- Message de commit : « LEC-xx : description », sur une seule ligne.
- Aucune mention de Copilot ni d'assistant, aucun trailer (Co-authored-by, Agent-Logs-Url ou autre).

## Secrets
- Ne jamais lire, ouvrir, afficher ou modifier .env, airflow/.env ou airflow/config/airflow.cfg.
- Ne jamais écrire de valeur de secret dans un fichier, un commit, une pull request ou un message. Utiliser uniquement env_var() et les secrets GitHub.

## Périmètre
- Travailler uniquement sur la branche indiquée. La branche main (version Snowflake) est gelée et n'est jamais modifiée.
- Respecter le périmètre du ticket ; demander avant de toucher un fichier hors périmètre.
