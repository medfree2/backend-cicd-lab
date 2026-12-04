# Validation HTTP complémentaire

Exécution du 4 décembre 2026 : [workflow 47348445320](https://github.com/medfree2/backend-cicd-lab/actions/runs/47348445320), commit applicatif `46ea53293622b220d7d7b56a63b1b16af6d92b7f`.

**54 contrôles réussis, 0 échec : 18 pour Spring Boot, 18 pour Express et 18 pour Laravel.** Les API ont été démarrées réellement dans Docker avec MySQL. Les suites propres aux trois langages ont également réussi dans cette exécution.

Pour ce pipeline, le contrat est exécuté avant publication et après téléchargement/redéploiement des quatre images GHCR. Les fichiers conservés ici correspondent au contrôle après redéploiement.

Les [résultats JSON](resultats.json) précisent les statuts attendus et obtenus pour chaque requête. Le [rapport XML](contrat-http.xml) conserve les noms des contrôles et leurs durées. Ces fichiers sont issus de l’artefact du workflow, sans résultats inventés.

Scénarios : santé SQL ; lecture sans clé ; écriture avec clé invalide ; nom vide ; prix négatif ; précision excessive ; dépassement du montant ; nom trop long ; création au prix zéro ; lecture ; PATCH conservant le nom ; PUT ; liste ordonnée ; modification relue ; suppression avec corps vide ; GET, PUT et DELETE après suppression.

Les tests créent puis nettoient leurs propres identifiants. Les preuves ne conservent ni clé API ni en-tête d’authentification. Les captures déjà intégrées au README restent associées à leur exécution source distincte.
