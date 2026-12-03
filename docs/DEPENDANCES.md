# Audit des dépendances

L5-Swagger 9 conserve une dépendance à doctrine/annotations, signalée comme abandonnée par Composer. Le code du lab utilise les attributs PHP OpenAPI. L’audit conserve le signalement de cette dépendance avec `--abandoned=report` ; les avis de vulnérabilité restent bloquants. Il ne s’agit pas d’ignorer un avis de sécurité. Cette dépendance doit être réévaluée lors d’une évolution du package L5-Swagger.

L’audit npm de production réalisé pendant la livraison signale 3 alertes modérées, sans alerte haute ou critique, dans la chaîne swagger-jsdoc / glob / minimatch. La documentation parcourt des fichiers définis par le projet ; aucune expression de glob fournie par le client HTTP n’est utilisée. Ces alertes restent à traiter par une mise à jour compatible avant une mise en production. Les tests fonctionnels réussis ne constituent pas une preuve d’absence de vulnérabilité.
