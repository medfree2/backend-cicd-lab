# Provenance et adaptations

Auteur : Mohammed Noureddine.

Le socle Laravel 12 provient du Lab 10, commit e0bc24d1ca1392da2cac82b7bd63fea81009ab8b. Les contrôleurs métier avancés ne sont pas montés dans le banc comparatif : le contrat ici est volontairement limité à `id`, `name`, `price` et utilise une base dédiée `products_db`. Le projet Lab 10 n’est pas modifié.

Spring reprend l’architecture JPA / Repository / contrôleur du Lab 3. Express reprend l’accès mysql2 paramétré et le pool du Lab 6. Les API utilisent désormais exactement le même schéma SQL pour les essais.

Adaptations des extraits du support : séparation réelle de nginx et PHP-FPM, migration hors du build d’image, identifiants de charge propres à chaque thread, authentification réellement vérifiée, condition de réussite de tous les tests avant publication, absence d’affichage des secrets. Aucune taille d’image ni performance n’est déduite d’un exemple fictif.
