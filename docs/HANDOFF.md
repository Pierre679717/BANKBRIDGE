# BankBridge — Note de passation

> Ce fichier dit où en est le projet. Mets-le à jour à la fin de chaque séance (2 minutes).

## Où j'en suis

- **Version :** V1 — Le pont
- **Semaine :** S00 — séance 1 faite ; séance longue partie 1 faite (arborescence + `.gitignore`)
- **Épic :** A — Le système hérité (COBOL)
- **Dernier tag poussé :** aucun
- **Prochain jalon :** A — `v0.1-cobol` (fin S06) — le legacy tient debout
- **Jalon qui compte pour l'alternance :** D — `v0.4-api` (fin S15) — l'API est testable en 30 secondes
- **Repo :** github.com/Pierre679717/BANKBRIDGE — public · clone local : `~/BANKBRIDGE` (HTTPS)

## Prochaine étape

**S00 · Séance longue, partie 2** — `docs/ARCHITECTURE.md` : vue d'ensemble, schéma ASCII,
rôle des dossiers, état honnête, pourquoi un pont plutôt qu'une réécriture.
- Commit prévu : `docs: add architecture overview`

**Ensuite :** S00 · Séance journal — `docs/JOURNAL.md` (`docs: start engineering journal`).

## Dernière séance

- **Carte :** S00 · Séance longue (partie 1) — arborescence et `.gitignore`
- **Commit poussé :** `00a8c64` — `chore: scaffold repository structure and gitignore`
- **Ce que j'ai compris :** `.gitkeep` est une convention (Git ne suit que des fichiers) ;
  `.gitignore` = ne versionner que ce qui ne se régénère pas ; `!motif` = exception ;
  `git check-ignore -v -n` pour tester ; `git add` sans `.` n'ajoute rien ;
  sur z/OS, sources, copylib et load modules sont dans des PDS séparés (copylib en SYSLIB).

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
