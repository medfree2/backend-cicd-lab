# Audit des dépendances

L5-Swagger 9 conserve une dépendance à doctrine/annotations, signalée comme abandonnée par Composer. Le code du lab utilise les attributs PHP OpenAPI. L’audit conserve le signalement de cette dépendance avec `--abandoned=report` ; les avis de vulnérabilité restent bloquants. Il ne s’agit pas d’ignorer un avis de sécurité. Cette dépendance doit être réévaluée lors d’une évolution du package L5-Swagger.
