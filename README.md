# Qualité des données clients

**Deux fiches peuvent partager une adresse e-mail et appartenir à deux personnes différentes.** Avant de les fusionner, je vérifie quels champs sont renseignés, lesquels sont valides et d’où vient chaque fiche.

Le projet d’origine portait sur 27 sources PostgreSQL. Cette démonstration utilise des contacts fictifs. Elle illustre trois étapes du travail.

| Question | Exemple à consulter |
| --- | --- |
| Peut-on exploiter les coordonnées ? | [Nettoyage avec Python et pandas](notebooks/01_data_cleaning_and_validation.ipynb) · Choix du téléphone principal, contrôle du format, taux de remplissage et repérage des doublons. |
| Comment rapprocher deux sources ? | [Requête PostgreSQL](sql/union_databases.sql) · Alignement des colonnes et des types, puis regroupement des lignes en conservant la source. |
| Comment réutiliser un contrôle ? | [Exemples de fonctions pandas](SNIPPETS.md) · Nettoyage, validation et visualisation. |

Le notebook crée ses données de démonstration. La requête SQL illustre le rapprochement de deux schémas et nécessite des tables correspondantes. Un doublon détecté reste une piste à vérifier avant toute fusion.

[Profil de Paul Fretté](https://github.com/paulfrettepro-collab) · [Licence MIT](LICENSE)
