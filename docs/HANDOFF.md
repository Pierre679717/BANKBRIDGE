# BankBridge — Note de passation

> Ce fichier dit où en est le projet. Mets-le à jour à la fin de chaque séance (2 minutes).

## Où j'en suis

- **Version :** V1 — Le pont
- **Semaine :** S01 — à commencer (S00 terminée)
- **Épic :** A — Le système hérité (COBOL)
- **Dernier tag poussé :** aucun
- **Prochain jalon :** A — `v0.1-cobol` (fin S06) — le legacy tient debout
- **Jalon qui compte pour l'alternance :** D — `v0.4-api` (fin S15) — l'API est testable en 30 secondes
- **Repo :** github.com/Pierre679717/BANKBRIDGE — public · clone local : `~/BANKBRIDGE` (HTTPS)

## Prochaine étape

**S01 · Séance 1** — `cobol/src/HELLO.cbl` : les 4 divisions, compilé avec `cobc -x`.
- Commit prévu : `feat(cobol): add compilable hello world program`

**Ensuite :** S01 · Séance 2 — `cobol/Makefile` (`build(cobol): add makefile with build and clean targets`).

## Dernière séance

- **Carte :** S00 · Séance journal — `docs/JOURNAL.md`
- **Commit poussé :** `e34bcae` — `docs: start engineering journal`
- **Ce que j'ai compris :** `>` écrase un fichier, `>>` ajoute à la fin ; mes 6 points de départ sont dans le journal.

## Points bloquants

- Aucun. Tous les outils sont installés (voir `docs/PREREQUISITES.md`).

## À reprendre plus tard

- S06 : le badge de build devra pointer vers `cobol.yml` ; faire `gh auth login` pour suivre la CI.
- S09 : utiliser le Maven Wrapper (`mvnw`) généré par start.spring.io.
- S18 : décider d'une licence (fichier `LICENSE`) avant d'en afficher le badge.

## Décisions prises

- Planning en semaines numérotées, sans dates ; repart de S00.
- L'ancien README (écrit avec les anciens plans : Angular 17, licence MIT, CI inexistante) est retiré.
  Il reste lisible dans l'historique : `git show ef158ec:README.md`. Le README public est honnête sur l'avancement.
- Maven 3.8.7 installé par apt (suffisant pour Spring Boot 3.3).
- GitHub CLI installé depuis le dépôt officiel (les paquets Ubuntu 2.45.x sont cassés).
- Cible : alternance « Java + modernisation COBOL » en SSII bancaire (AUBAY, SII, EKXEL…) et secteur financier LU.
- Jamais de clé API Anthropic dans le repo ; jamais de `.dat` ni de binaire versionné.
- `cobol/bin/` non versionné : créé par le Makefile, exclu par la règle `bin/`.
- `dashboard/` (Recette 6, optionnelle) non créé : hors priorité.
- Pas de `*.json` ni de `*.jar` dans le `.gitignore` (collection d'API, Maven Wrapper).
- `ARCHITECTURE.md` dans un commit `docs:` séparé (une intention par commit).
