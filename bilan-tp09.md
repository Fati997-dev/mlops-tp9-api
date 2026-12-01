# TP09 - Bilan

## Mesures (etapes 6 et 7)
| Mesure                          | req/s | mediane  | p95      |
|---------------------------------|-------|----------|----------|
| Modele charge une seule fois    | 23    | 47.9 ms  | 53.2 ms  |
| Modele recharge a chaque appel  | 9     | 102.4 ms | 123.1 ms |
| 1 processus, 20 clients         | 36    | 538.1 ms | 623.4 ms |
| 2 processus, 20 clients         | 63    | 296.9 ms | 506.7 ms |

## Securite (etapes 9 a 16)
| Pratique             | Attaque            | Brouillon | Version securisee |
|----------------------|--------------------|-----------|-------------------|
| 1 HTTPS              | espion             | cle et dossier lisibles en clair | octets chiffres illisibles |
| 2 Cle d'API          | dictionnaire       | cle 'admin' trouvee en 11 essais | 14 essais, 14 refus (401) |
| 3 Secrets            | docker history     | cle visible dans l'image | aucune cle dans l'image |
| 4 Validation         | entrees piegees    | 3 acceptees (200), 3 plantent (500) | 6 refusees (422) |
| 5 Limite de debit    | 100 requetes       | 100 reponses 200 | 60 reponses 200, 40 reponses 429 |
| 6 Erreurs discretes  | montant = abc      | trace detaillee (debug=True), puis Internal Server Error apres correction | 422 court, sans detail interne |
| 7 Sans privileges    | touch dans models/ | root, fichier pirate depose | utilisateur app, Permission denied |
| 8 Journal            | lecture des logs   | cle et donnees du client ecrites | id, version, proba, duree seulement |
