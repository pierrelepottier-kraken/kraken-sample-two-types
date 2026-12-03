# kraken-sample-two-types

Variante cassée : ce dépôt correspond à **deux** règles de détection (`python` et `dbt`). Il n'a pas de type unique.

Attendu dans la CI : `detect` échoue avec un message qui liste les types détectés, pas d'image publiée, pas de déploiement.

Le contrôle requis `kraken / lint-test` lit les marqueurs à la racine et affiche `Types détectés : python, dbt`.

## Limites

Ce dépôt n'a pas de `Dockerfile` : il ne passe pas tel quel le workflow du Lab 3b. Il sert à la détection des types, aux tests du projet et à la soutenance.
