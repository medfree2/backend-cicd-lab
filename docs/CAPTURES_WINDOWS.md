# Lab 13 — Six captures Windows après exécution

Lancer les commandes de démarrage du README depuis le dossier du projet. Exécuter un seul lab à la fois pour libérer les ports. Dans Swagger, autoriser localement la clé API, puis fermer la fenêtre d’autorisation avant de capturer. Le fichier `.env`, les mots de passe et les clés ne doivent pas apparaître.

| Fichier | Écran |
| --- | --- |
| `lab13-01.png` | **Images disponibles** : PowerShell : docker image ls après construction ou téléchargement des quatre images |
| `lab13-02.png` | **Conteneurs démarrés** : PowerShell : docker compose ps, services sains |
| `lab13-03.png` | **Réponse Spring** : Swagger Spring : requête exécutée, réponse HTTP visible |
| `lab13-04.png` | **Réponse Express** : Swagger Express : création exécutée, réponse 201 |
| `lab13-05.png` | **Réponse Laravel** : Swagger Laravel : consultation exécutée, réponse 200 |
| `lab13-06.png` | **Redémarrage vérifié** : PowerShell : arrêt, redémarrage sans reconstruction et résultat du script HTTP |

Utiliser `Windows + Maj + S` et enregistrer les images en PNG. Envoyer les six fichiers dans le chat pour les intégrer dans `docs/captures/` et les afficher directement dans le README. Les captures de code ou de pages GitHub ne remplacent pas ces écrans d’exécution.

Dans Swagger, le bloc cURL généré peut contenir la clé Bearer même lorsque la fenêtre d’autorisation est fermée. Cadrer uniquement le code HTTP et le corps de réponse ; exclure le bloc cURL et les en-têtes d’authentification.
