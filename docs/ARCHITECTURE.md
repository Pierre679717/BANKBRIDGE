# Architecture de BankBridge

## Vue d'ensemble

BankBridge est un petit système bancaire en COBOL, relié à une API REST en Java.
Le COBOL s'enseigne peu en France et la relève manque : je construis un pont
que d'autres pourront étudier.

## Schéma (architecture cible)

```text
[ Client HTTP ]
       |  requête HTTP (JSON)
       v
[ API REST (Spring Boot) ]       bridge-api/
       |  appel Java
       v
[ Pont Java (CobolBridge) ]      bridge-api/
       |  lance le programme
       v
[ Programme COBOL ]              cobol/
       |  lit / écrit
       v
[ Fichier indexé des comptes ]   data/
```

La réponse remonte le même chemin en sens inverse.

Le pont reçoit une demande de l'API, lance le programme COBOL correspondant,
puis récupère son résultat et son code retour pour les rendre à Java.
Sans lui, l'API n'aurait aucun moyen d'utiliser les programmes COBOL.

## Rôle des dossiers

| Dossier | Contenu |
|---|---|
| `cobol/src/` | Programmes COBOL |
| `cobol/copybooks/` | Descriptions de données partagées entre programmes |
| `data/seed/` | Génération des données de test |
| `bridge-api/` | API REST et pont Java |
| `postman/` | Requêtes prêtes à l'emploi pour tester l'API |
| `docs/` | Documentation |

## État actuel

Seule la structure du dépôt existe pour l'instant.

| Étape | Semaines | État |
|---|---|---|
| Programmes COBOL | S00 à S06 | En cours |
| Données de test | S07 à S08 | À venir |
| Pont Java | S09 à S12 | À venir |
| API REST | S13 à S15 | À venir |
| Couche IA | S16 à S17 | À venir |
| Docker et v1.0 | S18 | À venir |

## Pourquoi un pont plutôt qu'une réécriture

Beaucoup de banques font encore tourner leurs opérations sur du COBOL.
Tout réécrire en Java est risqué : on peut perdre des règles de gestion
accumulées depuis des décennies, que parfois seul le code documente encore.
Je préfère garder ce qui marche et le rendre accessible.
