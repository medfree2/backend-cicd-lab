# Validation réelle de la livraison

Le [pipeline 47118892415](https://github.com/medfree2/backend-cicd-lab/actions/runs/47118892415) a réussi le 3 décembre 2026 pour le commit `938980a2a2392db48c1b231c10a6cafc53907e3d`.

1. Les trois suites passent : Spring 4 tests, Express 5 tests, Laravel 4 tests.
2. Le job Docker attend ces trois validations et construit les quatre images.
3. Le script de vérification exécute 18 requêtes sur les API démarrées avec MySQL.
4. Les images sont publiées dans GHCR avec le SHA du commit comme étiquette.
5. Les conteneurs sont arrêtés, les images publiées sont téléchargées puis redémarrées sans reconstruction. Les 18 requêtes de vérification réussissent à nouveau.

| Image publiée | Étiquette |
| --- | --- |
| `ghcr.io/medfree2/backend-cicd-lab/spring` | `938980a2a2392db48c1b231c10a6cafc53907e3d` |
| `ghcr.io/medfree2/backend-cicd-lab/express` | même SHA |
| `ghcr.io/medfree2/backend-cicd-lab/laravel-php` | même SHA |
| `ghcr.io/medfree2/backend-cicd-lab/laravel-nginx` | même SHA |

Les preuves détaillées figurent dans [livraison](livraison), avec l’état des conteneurs, les images et les réponses HTTP.

La démonstration fonctionne sur le runner GitHub Actions puis est supprimée en fin de job. Ce résultat ne constitue pas un hébergement permanent accessible sur Internet. Aucun message Slack ni courriel n’a été envoyé.
