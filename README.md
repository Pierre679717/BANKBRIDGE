# BankBridge

> 🚧 **En construction** — V1 en cours de développement.
> Ce README décrit l'état réel du projet ; il s'enrichit à chaque étape.

## Le projet en 3 lignes

BankBridge relie un système bancaire hérité écrit en COBOL à une API REST moderne en Java/Spring Boot.
Le COBOL gère les comptes et les transactions par batch, sur des fichiers indexés, comme sur un mainframe.
Java expose ces traitements en API, puis une couche IA aide à documenter et moderniser le code COBOL.

## Feuille de route V1

- [ ] A — Le système hérité (COBOL) · `v0.1-cobol`
- [ ] B — Le jeu de données (1000 clients, IBAN luxembourgeois) · `v0.2-data`
- [ ] C — Le pont Java (ProcessBuilder, parser de copybooks) · `v0.3-bridge`
- [ ] D — L'API REST (pagination, erreurs RFC 7807, JWT, Swagger) · `v0.4-api`
- [ ] E — La couche IA (explication et proposition de modernisation) · `v0.5-ai`
- [ ] F — Packaging (Docker Compose, documentation) · `v1.0`

## Prérequis

Voir [docs/PREREQUISITES.md](docs/PREREQUISITES.md).
