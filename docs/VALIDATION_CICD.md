# Validation de la livraison CI/CD

Le [pipeline livré](https://github.com/medfree2/backend-cicd-lab/actions/runs/47202371622) a réussi le 3 décembre 2026 pour le commit `48bc7a023705d2071db068b1361ddda00cf98150`.

| Suite | Résultat | Rapport natif |
| --- | --- | --- |
| JUnit / Spring Boot | 4 tests, 0 échec | [XML Surefire](rapports/junit/TEST-com.example.product.ProductApiTest.xml) |
| Jest / Express | 5 tests, 0 échec | [XML](rapports/jest/results.xml), [HTML](rapports/jest/jest-report.html) |
| PHPUnit / Laravel | 4 tests, 14 assertions, 0 échec | [XML](rapports/phpunit/results.xml) |

Les trois suites doivent réussir avant la construction Docker. Les workflows YAML commentent les caches, les permissions, les rapports et les conditions de publication. Après construction, 18 requêtes HTTP vérifient les API démarrées avec MySQL. Les quatre images sont ensuite publiées sur GHCR, téléchargées, redémarrées sans construction et vérifiées à nouveau par 18 requêtes HTTP.

| Image publiée | Étiquette |
| --- | --- |
| `ghcr.io/medfree2/backend-cicd-lab/spring` | `48bc7a023705d2071db068b1361ddda00cf98150` |
| `ghcr.io/medfree2/backend-cicd-lab/express` | même SHA |
| `ghcr.io/medfree2/backend-cicd-lab/laravel-php` | même SHA |
| `ghcr.io/medfree2/backend-cicd-lab/laravel-nginx` | même SHA |

Les [preuves de livraison](livraison) contiennent les réponses HTTP, l’état des conteneurs et les références d’images. Les [captures du README](../README.md#captures-après-exécution) montrent les interfaces après redéploiement ainsi que le rapport Jest.

La démonstration fonctionne sur le runner puis est supprimée. Elle ne constitue pas un hébergement permanent. Les secrets aléatoires restent locaux à l’exécution.
