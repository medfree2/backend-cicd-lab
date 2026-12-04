# Rapport du Lab 13 — Pipeline CI/CD et livraison vérifiée

## Objectif et livrables

Livrer les trois API après validation automatique, publier des images identifiées et prouver leur redéploiement. Le [README](README.md) décrit l’installation et le pipeline. Les [workflows YAML](.github/workflows/) sont commentés. Les [rapports JUnit, Jest et PHPUnit](docs/rapports/) et les captures réelles sont conservés.

## Organisation du pipeline

```mermaid
flowchart TD
 S["Tests Spring : JUnit"] --> V["Construction et validation HTTP"]
 E["Tests Express : Jest et ESLint"] --> V
 L["Tests Laravel : PHPUnit"] --> V
 V --> P["Publication des quatre images GHCR"]
 P --> D["Téléchargement et redéploiement sans build"]
 D --> H["Vérification HTTP et captures"]
```

Le job de livraison dépend de la réussite des trois suites. Un échec empêche la publication des images de cette exécution. Les pull requests valident les tests sans publier. Seul le job de publication dispose de `packages: write` ; les tests n’ont que `contents: read`.

## Cache et reproductibilité

Maven, npm et Composer réutilisent les téléchargements via des caches associés aux fichiers de dépendances. Un cache n’est pas une preuve que les tests ont passé : les commandes sont rejouées. Le JAR Spring téléchargé provient du même workflow et du même commit.

Les images portent le SHA applicatif, ce qui permet de retrouver les sources livrées. Le pipeline utilise le jeton GitHub temporaire, sans PAT versionné. Les paramètres MySQL et la clé API de démonstration sont générés par exécution.

## Images et preuve de livraison

La [livraison historique validée](docs/VALIDATION_CICD.md) conserve la référence exacte du commit et des quatre images : Spring, Express, Laravel PHP-FPM, Laravel nginx. Les suites ont réussi : JUnit 4 tests, Jest 5 tests, PHPUnit 4 tests et 14 assertions.

Après le push GHCR, les conteneurs sont arrêtés, les images téléchargées puis relancées avec `--no-build`. Les réponses HTTP après cette étape prouvent l’exécution des images publiées. Le simple affichage d’un message de déploiement ne suffirait pas.

La suite supplémentaire [contrat HTTP](verification/contrat_http.py) effectue 54 contrôles avant publication et à nouveau après redéploiement. Les rapports JSON/XML sont inclus dans l’artefact de livraison. Ils ne contiennent pas la clé API.

## Gestion des échecs

- Échec de test : examiner le rapport natif de la suite ; aucune publication ne doit suivre.
- Échec de démarrage : consulter la santé et les journaux Docker, notamment la connexion MySQL.
- Échec de récupération GHCR : vérifier la référence SHA et les permissions du job.
- Échec après redéploiement : conserver les diagnostics et ne pas déclarer la livraison réussie.

Le laboratoire détruit son environnement à la fin. Sur un serveur réel, conserver la référence de l’image précédente et vérifier les migrations avant un retour arrière ; ce dépôt ne prétend pas démontrer un rollback sur un VPS.

## Bilan et limites

La livraison fournit les YAML, images GHCR, rapports des trois outils et documentation du pipeline. Le déploiement est une démonstration temporaire sur runner, pas un hébergement permanent. Les sept captures et leur provenance restent dans le README. Une mise en production demanderait un environnement protégé, une cible de déploiement et une gestion des secrets adaptées.
