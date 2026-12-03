# Lab 13 — Pipeline CI/CD avec GitHub Actions

## Objectif

Trois API produit fonctionnellement comparables : Java 21 / Spring Boot 3.5 / JPA, Node.js 22 / Express 5 / mysql2, PHP 8.4 / Laravel 12 / Eloquent. Les trois utilisent MySQL 8.4, la même table et les mêmes données. L’historique des projets précédents est expliqué dans [PROVENANCE.md](docs/PROVENANCE.md).

## Démarrage sous Windows

Installer Docker Desktop avec Docker Compose, Git et Python 3. La virtualisation matérielle doit être active pour Docker Desktop. Les trois runtimes n’ont pas besoin d’être installés sur Windows lorsqu’on utilise les conteneurs.

Dans PowerShell :

```powershell
git clone https://github.com/medfree2/backend-cicd-lab.git
cd backend-cicd-lab
python scripts/setup.py
docker compose up -d --build --wait --wait-timeout 240
docker compose ps
```

Le script crée `.env` avec des valeurs aléatoires pour la base, la clé API et APP_KEY. Il refuse d’écraser un fichier existant et n’affiche pas les secrets. MySQL n’est pas exposé sur un port hôte. Les API écoutent uniquement sur l’interface locale.

| API | Produits | Documentation interactive | Description exportée |
| --- | --- | --- | --- |
| Spring Boot | http://localhost:8080/api/products | http://localhost:8080/swagger-ui/index.html | /v3/api-docs |
| Express | http://localhost:3000/api/products | http://localhost:3000/api-docs | /openapi.json |
| Laravel | http://localhost:8000/api/products | http://localhost:8000/api/documentation | /docs/api-docs.json |

## Contrat HTTP et sécurité

| Méthode | Route | Réponse |
| --- | --- | --- |
| GET | `/api/health` | 200 si la connexion SQL répond |
| GET | `/api/products` | 200, tableau trié par ID |
| POST | `/api/products` | 201, produit créé |
| GET | `/api/products/{id}` | 200 / 404 |
| PUT | `/api/products/{id}` | 200, nom et prix remplacés |
| PATCH | `/api/products/{id}/price` | 200, seul le prix change |
| DELETE | `/api/products/{id}` | 204, corps vide |

Toutes les routes produit demandent `Authorization: Bearer <API_KEY>`. La santé et les interfaces de documentation restent consultables sans clé. Saisir la clé locale dans le bouton d’autorisation Swagger ou dans l’environnement Postman, jamais dans un fichier partagé. Ce mécanisme simple répond à l’exercice du Lab 11 ; il ne remplace pas les rôles et tokens Sanctum du Lab 10.

Corps de création / remplacement :

```json
{"name":"Clavier mécanique","price":79.99}
```

Le nom est obligatoire, limité à 255 caractères, et le prix est positif ou nul avec au maximum deux décimales et 99999999.99. Les erreurs de validation renvoient 400 sous Spring/Express et 422 sous Laravel. Un identifiant absent renvoie 404 ; une clé absente ou invalide renvoie 401. Les requêtes SQL sont paramétrées et les messages d’erreur ne révèlent pas la connexion SQL.

## Documentation OpenAPI

`openapi/openapi.yaml` décrit les six opérations produit, leurs corps, schémas, codes de réponse et le mécanisme Bearer. Le contenu JSON des fichiers `.yaml` est du YAML 1.2 valide. Springdoc génère aussi sa description depuis les annotations Java. Express intègre swagger-jsdoc et swagger-ui-express. Laravel utilise L5-Swagger et les attributs OpenAPI des contrôleurs ; le fichier généré est conservé dans `openapi/laravel-generated.json`.

```powershell
npm ci
node scripts/validate-openapi.cjs
```

Les fichiers peuvent être importés dans Postman avec « Importer ». Les collections prêtes à l’emploi figurent dans `postman/` avec un environnement par backend. Renseigner localement `API_KEY` à partir du `.env`. La création enregistre automatiquement l’identifiant réutilisé par les requêtes suivantes.

## Tests

Java : `mvn -B -f spring-api/pom.xml verify`.  
Express : `npm ci --prefix express-api`, puis `npm run lint --prefix express-api` et `npm test --prefix express-api`.  
Laravel : `composer install --working-dir=laravel-api`, copier son `.env.example` vers `.env`, puis depuis `laravel-api`, `php artisan key:generate` et `php artisan test`.

Pour Newman, Node.js 22 est requis sur le poste de lancement. Les API doivent déjà tourner. Sous PowerShell :

```powershell
npm ci
$ligne = Get-Content .env | Where-Object { $_ -like "API_KEY=*" }
$env:API_KEY = $ligne.Substring(8)
npm run test:api
Remove-Item Env:API_KEY
```

Newman vérifie santé, refus sans clé, création, liste, consultation, remplacement, modification de prix, suppression et 404 après suppression. Il produit des rapports HTML et JSON dans `results/newman`. La clé est masquée dans les rapports sauvegardés. Le script `scripts/smoke.py` ajoute 18 requêtes HTTP réelles et conserve les réponses sans en-têtes sensibles.

## Docker et diagnostics

Les Dockerfiles utilisent plusieurs étapes, ne copient pas `.env`, les dépendances de développement ni les caches locaux. Spring et Express tournent sans utilisateur root. Laravel sépare FPM et nginx dans deux conteneurs ; la limite mémoire cumulée est de 512 MiB. Les trois API ont des contrôles de santé qui interrogent la base. Les données initiales sont créées par MySQL, pas pendant le build d’image.

```powershell
docker compose logs spring-api
docker compose logs laravel-php laravel-api
docker image ls
docker compose down
```

Les volumes sont conservés par `down`. La suppression volontaire du volume de test avec `down -v` remet le laboratoire à zéro. Ne pas connecter les scripts de mesure ou les tests à une base personnelle. La taille réelle des images est à lire dans `results/images.txt` ; la livraison ne prétend pas atteindre arbitrairement 100 ou 120 Mo.

## Vérification automatique et preuves

Le workflow **Pipeline CI-CD** exécute les tests des trois langages, puis construit et démarre le Compose réel. Il vérifie les endpoints, conserve les rapports, journaux Docker et tailles des images comme artefacts GitHub Actions. La suite Laravel est rejouée sur un service MySQL de test distinct.

Voir les exécutions dans l’onglet Actions. Les preuves de l’exécution livrée et les captures réelles sont dans `docs/` lorsqu’elles ont été rapatriées. Les QCM MLIAEdu ne sont pas passés par ces scripts.

## Références

- [Consignes du Lab 11](https://mliaedu.toubkalit.com/student/courses/53/labs/512)
- [Springdoc](https://springdoc.org/)
- [L5-Swagger](https://github.com/DarkaOnLine/L5-Swagger)
- [Démarrage et santé Docker Compose](https://docs.docker.com/compose/how-tos/startup-order/)
- [Newman](https://github.com/postmanlabs/newman)

## Pipeline du Lab 13

Trois workflows appelables distincts : `spring-ci.yml`, `express-ci.yml`, `laravel-ci.yml`. Le workflow `pipeline.yml` les appelle en parallèle et exige leur réussite à tous avant le job Docker. Les rapports JUnit, Node.js JUnit et PHPUnit sont conservés même en cas d’échec. ESLint bloque une livraison si le code Express est invalide. Maven, npm et Composer utilisent des caches basés sur leurs fichiers de dépendances.

Le job Docker construit les images, les démarre avec MySQL, puis vérifie les trois API. Il publie ensuite quatre images GHCR étiquetées avec le SHA exact du commit : Spring, Express, Laravel PHP-FPM et Laravel nginx. Il arrête les services, récupère les images publiées, les redémarre sans build et rejoue les tests HTTP. Une simple commande `echo` n’est pas présentée comme un déploiement.

Les permissions sont limitées à `contents: read` pour les tests ; seul le job de publication reçoit `packages: write`. Les pull requests ne publient ni ne déploient d’images. Aucun PAT ni mot de passe de registre n’est nécessaire : le workflow utilise le GITHUB_TOKEN temporaire du job. Les paramètres MySQL et API de démonstration sont générés par exécution, sans impression des secrets.

La démonstration tourne sur le runner GitHub Actions et est supprimée après les vérifications. Elle ne constitue pas un site hébergé en permanence. Pour un VPS réel, ajouter un environnement GitHub protégé, les secrets de destination et une étape de déploiement adaptée. Aucun serveur externe existant n’est modifié.

Les bonus canary, Trivy et notification Slack sont des prolongements du support, non requis par la grille. Aucun message Slack n’est envoyé. Dependabot est configuré pour Maven, npm, Composer et GitHub Actions.

[Consignes du Lab 13](https://mliaedu.toubkalit.com/student/courses/53/labs/514).

## Livraison vérifiée

Le [pipeline complet a réussi](docs/VALIDATION_CICD.md) : trois suites de tests, quatre images publiées dans GHCR et déploiement de démonstration vérifié par HTTP. La démonstration est temporaire sur GitHub Actions.

## Captures d’écran réelles

Ces captures proviennent du navigateur et montrent les fichiers du dépôt et les étapes réellement exécutées. Une étape réussie ne signifie pas que toute la chaîne est terminée.

### 1. Présentation du projet

![Présentation du projet](docs/captures/lab13-01.jpg)

### 2. Configuration Docker Compose

![Configuration Docker Compose](docs/captures/lab13-02.jpg)

### 3. Contrat OpenAPI

![Contrat OpenAPI](docs/captures/lab13-03.jpg)

### 4. Pipeline de livraison

![Pipeline de livraison](docs/captures/lab13-04.jpg)

### 5. Tests Laravel exécutés sur GitHub Actions

![Tests Laravel exécutés sur GitHub Actions](docs/captures/lab13-05.jpg)

### 6. Pipeline complet et déploiement de démonstration réussis

![Pipeline complet et déploiement de démonstration réussis](docs/captures/lab13-06.jpg)
