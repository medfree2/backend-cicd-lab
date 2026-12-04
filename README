# LAB 13 — Pipeline CI/CD pour trois API backend

Ce laboratoire livre un pipeline GitHub Actions qui teste **Spring Boot, Express.js et Laravel**, construit quatre images Docker, les publie sur **GHCR**, puis vérifie leur redéploiement. Les workflows YAML, les rapports natifs et les captures d’exécution sont inclus.

## 1. Prérequis, configuration et lancement

Prérequis : Git, Python 3, Docker Desktop avec Compose et virtualisation active. Node.js 22 est nécessaire pour les outils Newman locaux. Les tests hors Docker nécessitent aussi Java 21/Maven et PHP 8.4/Composer.

```powershell
git clone https://github.com/medfree2/backend-cicd-lab.git
cd backend-cicd-lab
python scripts/setup.py
docker compose config --quiet
docker compose up -d --build --wait --wait-timeout 240
docker compose ps
```

Le script crée le fichier local `.env` avec les paramètres MySQL, `API_KEY` et `APP_KEY`, sans les afficher. Un fichier existant est conservé. Les API utilisent les ports locaux **8080, 3000 et 8000** ; MySQL reste sur le réseau interne.

| Sous-projet | Technologie | Documentation interactive |
| --- | --- | --- |
| [spring-api](spring-api/) | Java 21, Spring Boot, JPA | http://localhost:8080/swagger-ui/index.html |
| [express-api](express-api/) | Node.js 22, Express, mysql2 | http://localhost:3000/api-docs |
| [laravel-api](laravel-api/) | PHP 8.4, Laravel, Eloquent | http://localhost:8000/api/documentation |
| [sql](sql/) | Schéma et données MySQL 8.4 | Base dédiée `products_db` |
| [.github/workflows](.github/workflows/) | Tests, build, publication et démonstration | Onglet Actions du dépôt |

Les routes produit exigent `Authorization: Bearer <API_KEY>`. La santé `/api/health` vérifie aussi la connexion SQL. La description du contrat commun figure dans [OpenAPI](openapi/openapi.yaml).

## 2. Comprendre la CI et la livraison continue

La **CI** compile et teste une modification pour détecter les régressions avant livraison. La **livraison continue** prépare un artefact identifié, puis vérifie qu’il fonctionne après installation. Ici, l’artefact est l’image Docker étiquetée par le SHA du commit.

| Élément GitHub Actions | Rôle dans ce dépôt |
| --- | --- |
| Événement | Push sur main, pull request ou lancement manuel |
| Workflow | Fichier YAML définissant l’automatisation |
| Job | Ensemble d’étapes exécutées sur un runner |
| Étape | Commande ou action réutilisable |
| Dépendance `needs` | Empêche la construction avant réussite des trois suites |
| Artefact | Rapport ou JAR conservé et réutilisé par la même exécution |
| Cache | Réutilisation des téléchargements ; les tests sont quand même rejoués |

```mermaid
flowchart TD
 S["JUnit : Spring"] --> V["Build et vérification HTTP"]
 E["Jest et ESLint : Express"] --> V
 L["PHPUnit avec MySQL : Laravel"] --> V
 V --> P["Publication GHCR avec le SHA"]
 P --> D["Téléchargement et redéploiement sans build"]
 D --> H["Tests HTTP et captures après redéploiement"]
```

## 3. Workflows et tests par technologie

| Workflow commenté | Commandes principales | Résultat et artefact |
| --- | --- | --- |
| [spring-ci.yml](.github/workflows/spring-ci.yml) | `mvn -B -f spring-api/pom.xml verify` | JUnit/Surefire et JAR |
| [express-ci.yml](.github/workflows/express-ci.yml) | `npm ci`, ESLint, `npm run test:junit` dans express-api | Jest XML et HTML |
| [laravel-ci.yml](.github/workflows/laravel-ci.yml) | Composer, `php artisan test --log-junit results.xml`, audit Composer | PHPUnit XML |
| [pipeline.yml](.github/workflows/pipeline.yml) | Appel des trois workflows, build, push, pull et tests réels | Rapports de livraison et captures |

ESLint est bloquant : une analyse statique échouée empêche le succès du job Express. Les suites couvrent l’authentification, la validation, le CRUD et les erreurs. Les rapports sont conservés même en cas d’échec.

### Base de test et variables

Le job Laravel démarre un service **MySQL 8.4 isolé**. Il fournit explicitement `DB_CONNECTION=mysql`, `DB_HOST=127.0.0.1`, `DB_PORT=3306`, `DB_DATABASE=test_db` et le compte de test. Ces valeurs sont éphémères et distinctes du `.env` de démonstration.

Le fichier PHPUnit propose SQLite en mémoire pour une exécution locale sans variables préexistantes. En CI, les variables MySQL exportées par le job prennent priorité. Les API construites dans Docker sont également testées avec un véritable MySQL dans le Compose.

### Caches et secrets

Maven utilise le cache associé au `pom.xml`, npm celui associé au `package-lock.json` et Composer celui associé au `composer.lock`. Un cache réduit les téléchargements, sans remplacer une validation.

Les jobs de test disposent de `contents: read`. Seul le job Docker reçoit `packages: write`. L’authentification GHCR utilise le `GITHUB_TOKEN` temporaire du job ; aucun PAT n’est versionné. Les clés de démonstration sont générées pour chaque exécution. Les pull requests ne publient pas d’images et ne déploient pas la démonstration.

## 4. Construction, publication et redéploiement

Les [Dockerfiles Spring](spring-api/Dockerfile), [Express](express-api/Dockerfile) et [Laravel](laravel-api/Dockerfile) séparent construction et exécution. Laravel utilise deux cibles : PHP-FPM et nginx.

Le job Docker n’est autorisé qu’après réussite des trois suites, sur main et hors pull request :

1. Construire les quatre images et démarrer les API avec MySQL.
2. Exécuter le smoke test et les 54 contrôles du contrat HTTP.
3. Publier les images GHCR portant le SHA exact.
4. Arrêter les conteneurs, télécharger les images publiées et redémarrer avec `--no-build`.
5. Rejouer les vérifications HTTP et prendre les captures.

Les tests post-déploiement ne se limitent pas à constater qu’un conteneur est actif : ils vérifient les codes HTTP, la validation, le contenu des produits, les modifications relues et les suppressions.

### Images publiées et preuve

| Image GHCR | Référence |
| --- | --- |
| `ghcr.io/medfree2/backend-cicd-lab/spring` | SHA du commit livré |
| `ghcr.io/medfree2/backend-cicd-lab/express` | Même SHA |
| `ghcr.io/medfree2/backend-cicd-lab/laravel-php` | Même SHA |
| `ghcr.io/medfree2/backend-cicd-lab/laravel-nginx` | Même SHA |

La [livraison documentée](docs/VALIDATION_CICD.md) donne les références exactes et les fichiers de preuve. La [validation complémentaire du 4 décembre](docs/verification-http/EXECUTION.md) confirme **54 contrôles réussis après redéploiement GHCR** pour le commit `46ea53293622b220d7d7b56a63b1b16af6d92b7f`.

## 5. Résultats exécutés et commandes de reproduction

| Suite | Résultat vérifié | Rapport livré |
| --- | --- | --- |
| JUnit / Spring | 4 tests réussis | [XML natif](docs/rapports/junit/TEST-com.example.product.ProductApiTest.xml) |
| Jest / Express | 5 tests réussis | [XML](docs/rapports/jest/results.xml), [HTML](docs/rapports/jest/jest-report.html) |
| PHPUnit / Laravel | 4 tests, 14 assertions réussies | [XML natif](docs/rapports/phpunit/results.xml) |
| Contrat HTTP post-redéploiement | 54 contrôles, aucun échec | [JSON](docs/verification-http/resultats.json), [XML](docs/verification-http/contrat-http.xml) |

Depuis la racine, après démarrage des services :

```powershell
$ligne = Get-Content .env | Where-Object { $_ -like "API_KEY=*" }
$env:API_KEY = $ligne.Substring(8)
python scripts/smoke.py
python verification/contrat_http.py
Remove-Item Env:API_KEY
```

Pour rejouer les suites localement : Maven depuis la racine ; `npm ci --prefix express-api` puis `npm run lint --prefix express-api` et `npm run test:junit --prefix express-api` ; Composer puis PHPUnit depuis `laravel-api`, après préparation de son environnement.

```powershell
docker compose logs --tail 50 spring-api express-api laravel-php laravel-api
docker compose down
```

`down` conserve le volume. `down -v` efface volontairement les seules données du laboratoire.

## 6. DevSecOps, diagnostic et conclusion

L’audit Composer bloque les avis de sécurité détectés. [Dependabot](.github/dependabot.yml) surveille Maven, npm, Composer et les actions. Les secrets et dépendances locales sont exclus des contextes Docker. Les journaux et rapports sont conservés pour diagnostiquer un échec.

En cas d’échec de test, corriger le rapport concerné avant livraison. En cas d’échec SQL, vérifier les variables et le healthcheck. En cas d’échec GHCR, vérifier les droits du job et la référence SHA. Une capture de workflow ne remplace pas la preuve HTTP du redéploiement.

Les prolongements possibles sont un scan d’images, un déploiement canary et un retour arrière contrôlé. Ils ne sont pas présentés comme exécutés. Le déploiement actuel est une **démonstration temporaire sur runner**, pas un hébergement permanent. Un VPS demanderait une cible de déploiement et une gestion dédiée des secrets.

## 7. Correspondance des 22 étapes et des livrables

| Étapes | Réalisation et preuve |
| --- | --- |
| 1–4 : prérequis, CI/CD, architecture et dépôt | Sections 1–2 de ce README, trois sous-projets et workflow principal |
| 5–6 : Spring et JUnit | spring-ci.yml et rapport JUnit natif |
| 7–8 : Express et analyse statique | express-ci.yml, ESLint et rapports Jest |
| 9–11 : Laravel, MySQL et environnement de test | laravel-ci.yml et section « Base de test et variables » |
| 12–13 : caches et secrets | Workflows appelables, clés de cache et permissions minimales |
| 14–16 : images des trois technologies | Dockerfiles des trois sous-projets |
| 17–18 : build et GHCR | Jobs de construction et publication dans pipeline.yml |
| 19–20 : livraison et smoke tests | Pull, redémarrage sans build, réponses HTTP et 54 contrôles |
| 21–22 : DevSecOps, approfondissement et conclusion | Section 6, audit Composer, Dependabot et limites explicites |

Le [rapport complet](RAPPORT.md) et la [provenance des projets](docs/PROVENANCE.md) complètent ce README.

## Captures après exécution

Les 7 captures ci-dessous proviennent des applications ou des rapports réellement exécutés, dans Docker sur un runner Linux avec Chromium.

[Exécution source](https://github.com/medfree2/backend-cicd-lab/actions/runs/47202371622) · commit `48bc7a023705d2071db068b1361ddda00cf98150` · [provenance et empreintes](docs/preuves-captures/execution.json).

### Spring Boot : consultation après redéploiement GHCR

![Spring Boot : consultation après redéploiement GHCR](docs/captures/lab13-01.jpg)

### Spring Boot : création après redéploiement GHCR

![Spring Boot : création après redéploiement GHCR](docs/captures/lab13-02.jpg)

### Express : consultation après redéploiement GHCR

![Express : consultation après redéploiement GHCR](docs/captures/lab13-03.jpg)

### Express : création après redéploiement GHCR

![Express : création après redéploiement GHCR](docs/captures/lab13-04.jpg)

### Laravel : consultation après redéploiement GHCR

![Laravel : consultation après redéploiement GHCR](docs/captures/lab13-05.jpg)

### Laravel : création après redéploiement GHCR

![Laravel : création après redéploiement GHCR](docs/captures/lab13-06.jpg)

### Jest : rapport HTML des tests exécutés

![Jest : rapport HTML des tests exécutés](docs/captures/lab13-07.jpg)

