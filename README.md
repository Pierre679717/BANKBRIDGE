# BANKBRIDGE
Pont entre un système bancaire COBOL legacy et une API Java/REST moderne, avec couche IA de modernisation assistée. Modèle RACF-like, piste d'audit immuable, conformité CSSF/DORA. Inspiré du secteur financier luxembourgeois.

# BankBridge 🏦

![Build Status](https://img.shields.io/github/actions/workflow/status/Pierre679717/bankbridge/ci.yml?branch=main&label=build)
![COBOL](https://img.shields.io/badge/COBOL-GnuCOBOL%203.1-blue)
![Java](https://img.shields.io/badge/Java-21%20LTS-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3-green)
![Angular](https://img.shields.io/badge/Angular-17-red)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

> **Un pont entre deux mondes : le mainframe COBOL et le Java moderne.**
>
> BankBridge simule l'interconnexion entre un système bancaire COBOL legacy et une plateforme Java/REST moderne, avec une couche d'IA assistant la modernisation du code, inspiré des défis réels du secteur financier luxembourgeois.

---

## Table des matières

- [Vision du projet](#vision-du-projet)
- [Architecture](#architecture)
- [Stack technique](#stack-technique)
- [Quick Start](#quick-start)
- [Fonctionnalités par version](#fonctionnalités-par-version)
- [Sécurité & Conformité](#sécurité--conformité)
- [Couche IA](#couche-ia)
- [Tests](#tests)
- [Roadmap](#roadmap)
- [Réflexion d'architecture](#réflexion-darchitecture)

---

## Vision du projet

Les banques luxembourgeoises traitent des milliards de transactions quotidiennes sur des systèmes COBOL écrits dans les années 70-80. Ces systèmes ne peuvent pas être éteints, ils doivent être **modernisés progressivement**, composant par composant, sans interrompre la production.

BankBridge matérialise cette réalité : au lieu de réécrire le legacy, on construit un **pont intelligent** autour de lui. Le COBOL reste le moteur de traitement ; Java expose une API REST moderne ; une couche IA assiste l'analyse et la migration du code, exactement comme le font Clearstream, SWIFT ou BNY Mellon Luxembourg aujourd'hui.

```
┌─────────────────────────────────────────────────────────┐
│             ANGULAR DASHBOARD (v1 optionnel)            │
└────────────────────┬────────────────────────────────────┘
                     │ HTTP/JSON
                     ▼
┌─────────────────────────────────────────────────────────┐
│           JAVA SPRING BOOT — API REST                   │
│   /api/accounts  /api/transactions  /api/explain        │
│   + Actuator + Prometheus + logs JSON structurés        │
└──────┬──────────────────────────────────┬───────────────┘
       │ ProcessBuilder / fichiers        │ Anthropic API
       ▼                                  ▼
┌─────────────────┐              ┌────────────────────────┐
│  COBOL PROGRAMS │              │   AI MODERNIZATION     │
│  ACCOUNTS-MGT   │              │   Documentation auto   │
│  TRANS-BATCH    │              │   Analyse vulnérabilités│
│  EXPORT-JSON    │              │   Migration assistée   │
└────────┬────────┘              └────────────────────────┘
         │
         ▼
┌─────────────────┐   ┌──────────────────┐   ┌──────────────────┐
│  PostgreSQL 16  │   │  RACF-LIKE ENGINE│   │ HASHICORP VAULT  │
│  (stand-in DB2) │   │  profils / droits│   │ secrets & clés   │
└─────────────────┘   └──────────────────┘   └──────────────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │   AUDIT TRAIL     │
                    │  append-only      │
                    │  chaînage de hash │
                    │  (conforme CSSF)  │
                    └───────────────────┘
```

---

## Stack technique

| Couche | Technologie | Version |
|--------|-------------|---------|
| Legacy | GnuCOBOL | 3.1+ |
| Bridge API | Spring Boot + Maven | 3.3 / 3.9+ |
| Base de données | PostgreSQL (stand-in DB2) | 16 |
| Gestion des secrets | HashiCorp Vault | latest |
| Authentification | Keycloak / OAuth2 + JWT | latest |
| Observabilité | Prometheus + Grafana | latest |
| IA | API Anthropic (Claude) | Sonnet 4 |
| Frontend (optionnel) | Angular | 17 |
| Tests de charge | k6 | latest |
| Tests d'intégration | Testcontainers | latest |
| Pentest | OWASP ZAP | latest |
| CI/CD | GitHub Actions + Trivy | — |
| Orchestration | Docker Compose v2 | — |
| Runtime | Java JDK 21 LTS / WSL2 Ubuntu 22.04 | — |

---

## Quick Start

```bash
# Cloner le repo
git clone https://github.com/Pierre679717/bankbridge.git
cd bankbridge

# Générer les données de seed (1000 clients, 2500 comptes LU, 50k transactions)
make seed

# Lancer tout l'écosystème (base, API, COBOL, Prometheus, Grafana, Vault)
docker compose up

# L'API est disponible sur http://localhost:8080
# Swagger UI : http://localhost:8080/swagger-ui.html
# Grafana : http://localhost:3000
# Vault UI : http://localhost:8200
```

> **Note :** Toutes les versions sont épinglées dans `docker-compose.yml` — l'environnement est 100% reproductible.

---

## Fonctionnalités par version

### v1.0 — Le pont fondamental

Le cœur du projet : un système COBOL fonctionnel bridgé à une API REST Java.

**Côté COBOL**
- `ACCOUNTS-MGT.cbl` — gestion des comptes (CREATE / READ / UPDATE / LIST) avec fichiers indexés VSAM-like
- `TRANS-BATCH.cbl` — traitement batch des transactions : lecture, validation, débit/crédit, rapport
- `EXPORT-JSON.cbl` — export des données pour consommation par l'API Java
- Copybooks structurés (`ACCOUNT.cpy`, `TRANSACTION.cpy`, `CUSTOMER.cpy`)

**Côté Java**
- Double mécanisme de bridge : `ProcessBuilder` (exécution directe) + fichiers partagés (pattern mainframe réel)
- `CopybookParser` — composant clé qui parse un copybook COBOL et génère le schéma Java correspondant, avec conversion EBCDIC → UTF-8
- Données de seed : IBAN au format luxembourgeois (`LU...`)

**API REST — endpoints principaux**

```
GET    /api/v1/accounts              Liste paginée des comptes
GET    /api/v1/accounts/{id}         Détail d'un compte
GET    /api/v1/accounts/{id}/balance Solde courant
GET    /api/v1/accounts/{id}/transactions  Historique
POST   /api/v1/transactions          Nouvelle transaction
POST   /api/v1/batch/run             Déclenche le batch COBOL
GET    /api/v1/batch/{jobId}/status  Suivi du job
GET    /api/v1/batch/{jobId}/report  Rapport de batch
GET    /api/v1/explain/{program}     Documentation IA du programme COBOL
POST   /api/v1/modernize/{program}   Suggestion de migration Java (IA)
```

---

### v2.0 — Production & Réalisme Mainframe

Le passage du prototype au système qu'un ingénieur d'exploitation regarderait sans rire.

**Persistance réelle**
- Migration des flat files vers PostgreSQL 16 avec SQL embarqué (`EXEC SQL`) en COBOL — exactement le pattern DB2 en production bancaire
- Schéma relationnel fidèle aux copybooks : montants en `DECIMAL(15,2)` (jamais de float sur de l'argent)
- `ocesql` pour la précompilation SQL embarqué contre PostgreSQL

**JCL réel**
- Fichiers JCL authentiques avec DD statements, DISP, codes retour (`RC=0/4/8/12`) et exécution conditionnelle
- Mini-interpréteur Python/bash qui exécute les jobs COBOL en respectant la sémantique JCL

**Transactionnel online (CICS-like)**
- Module COBOL au style `EXEC CICS` documentant le modèle pseudo-conversationnel
- Distinction batch (volume, différé) vs online (unitaire, temps réel) — documentée et démontrée

**Observabilité**
- Logs JSON structurés (Logback) avec id de corrélation par opération
- Métriques Spring Actuator + Micrometer exposées sur `/actuator/prometheus`
- Dashboard Grafana avec panneaux : transactions/s, latence bridge COBOL, taux de rejet, durée batchs
- Health checks : base, binaire COBOL, espace disque

---

### v3.0 — BankBridge Secured + IA avancée

Le palier qui cesse d'être "un projet de modernisation" pour devenir une démonstration de maturité sécurité.

Voir [Sécurité & Conformité](#sécurité--conformité) et [Couche IA](#couche-ia) ci-dessous.

---

## Sécurité & Conformité

> **Posture honnête :** ce projet simule les mécanismes de sécurité d'un mainframe bancaire — il ne prétend pas les remplacer. Chaque élément simulé est clairement documenté comme tel.

### Modèle d'autorisation RACF-like

RACF (IBM) et ACF2 (Broadcom) sont les gardiens des mainframes bancaires réels. BankBridge en transpose la sémantique :

```java
// Sémantique RACF : profil le plus spécifique couvrant la ressource
record AccessRequest(String profile, String resource, Access level) {}

boolean permit(AccessRequest r) {
    var rule = racfDb.bestMatch(r.profile(), r.resource());
    return rule != null && rule.grants(r.level()); // READ < UPDATE < ALTER
}
```

Profils de démonstration :
- `TELLER` — lecture + création de transactions
- `AUDITOR` — lecture seule + accès piste d'audit
- `ADMIN` — accès complet

Voir [`docs/SECURITY-RACF.md`](docs/SECURITY-RACF.md) — comparaison RACF vs ACF2 vs Top Secret (CA), profils discrets vs génériques, UACC.

### Sécurité bout-en-bout

- **Secrets dans HashiCorp Vault** — zéro credential en dur dans le code ou les fichiers de configuration
- **OAuth2 / JWT** via Keycloak — tokens courts, refresh, scopes liés aux profils RACF
- **mTLS** entre l'API et la couche COBOL — authentification mutuelle documentée
- **Chiffrement au repos** des données sensibles (IBAN, soldes) — aucun IBAN en clair dans les logs

### Piste d'audit immuable

Chaque opération génère une entrée d'audit avec chaînage de hash — toute modification a posteriori casse la chaîne de vérification :

```java
record AuditEntry(long seq, Instant ts, String actor,
                  String action, String resource,
                  String prevHash, String hash) {}

String compute(AuditEntry e) {
    return sha256(e.seq() + e.ts() + e.actor() + e.action()
                + e.resource() + e.prevHash());
}
```

- Endpoint `GET /api/v1/audit` — accessible au profil `AUDITOR` uniquement
- Test automatisé qui prouve qu'une modification d'entrée passée casse la vérification

### Conformité réglementaire (CSSF / RGPD / DORA)

Voir [`docs/COMPLIANCE.md`](docs/COMPLIANCE.md) :

| Exigence | Élément BankBridge |
|----------|-------------------|
| Traçabilité (CSSF) | Piste d'audit immuable |
| Contrôle d'accès (CSSF) | Modèle RACF-like |
| Protection des secrets | HashiCorp Vault |
| Minimisation des données (RGPD) | Masquage IBAN dans les logs |
| Droit à l'effacement (RGPD) | Endpoint de purge documenté |
| Résilience opérationnelle (DORA) | Idempotence des batchs, reprise sur échec |

Voir aussi [`docs/THREAT-MODEL.md`](docs/THREAT-MODEL.md) — modélisation des menaces et contre-mesures.

---

## Couche IA

> **Principe éthique cardinal :** aucune réécriture n'est appliquée automatiquement en production. L'IA propose, le système valide techniquement, **l'humain décide toujours**.

### Documentation automatique

```
GET /api/v1/explain/{programName}
```

Analyse un programme COBOL et retourne une documentation structurée : objectif, entrées/sorties, dépendances, complexité (1-5), risques de maintenance.

### Migration assistée avec boucle de validation

```
POST /api/v1/modernize/{programName}
```

Pipeline en 3 étapes pour éviter les hallucinations :

```
1. claude.rewrite(cobolSource)          → proposition Java/Spring
2. claude.verifySemantics(cobol, prop)  → auto-revue de cohérence
3. javac(prop) && regressionTests(prop) → validation technique
4. return { propose, check, compiles, status: HUMAN_REVIEW_REQUIRED }
```

### Détection de vulnérabilités dans le legacy

```
POST /api/v1/security/analyze/{programName}
```

Analyse d'un programme COBOL sous l'angle sécurité : gestion des erreurs absente, données sensibles loggées, contrôles d'accès manquants, débordements potentiels.

### Positionnement watsonx

Voir [`docs/AI-MODERNIZATION.md`](docs/AI-MODERNIZATION.md) — comparaison de l'approche BankBridge avec IBM watsonx Code Assistant for Z, et pourquoi les principes sont identiques.

---

## Tests

| Niveau | Outil | Ce qui est testé |
|--------|-------|-----------------|
| Unitaire | JUnit 5 | CopybookParser — cas tordus, formats réels |
| Intégration | Testcontainers | API + PostgreSQL réel en conteneur jetable |
| Non-régression batch | Jeux de données + diff | Rapports COBOL identiques avant/après |
| Charge | k6 | Latence p95, point de rupture, throughput max |
| Sécurité | OWASP ZAP | Scan de l'API en boîte noire |
| Images Docker | Trivy (CI/CD) | Vulnérabilités des images en pipeline |

---

## Roadmap

Ce qui est documenté comme "production réelle" mais hors scope du prototype :

- [ ] DB2 for z/OS réel via émulateur Hercules (trou noir temporel assumé — PostgreSQL suffit pour la démonstration)
- [ ] CICS réel via Open Liberty CICS Transaction Gateway
- [ ] JCL exécuté sur vrai z/OS (IBM Z Xplore)
- [ ] `ocesql` full pour la précompilation SQL embarqué
- [ ] OAuth2 enterprise-grade (Keycloak cluster)
- [ ] mTLS complet avec PKI dédiée

---

## Réflexion d'architecture

### Pourquoi PostgreSQL et pas DB2 ?

DB2 for z/OS nécessite z/OS, qui nécessite un émulateur Hercules — soit plusieurs semaines de setup pour un gain de crédibilité marginal sur un projet portfolio. PostgreSQL configuré avec des types `DECIMAL`, des curseurs et du SQL embarqué est fonctionnellement représentatif. En production réelle, seul le driver JDBC changerait. L'honnêteté technique vaut mieux que l'héroïsme qui ne finit jamais.

### Pourquoi le double mécanisme de bridge ?

`ProcessBuilder` (exécution directe) et fichiers partagés (pattern mainframe) coexistent parce qu'ils représentent deux réalités : les migrations récentes utilisent des appels directs, les banques historiques communiquent encore via fichiers entre les systèmes. Montrer les deux signale une compréhension de l'écosystème réel.

### Pourquoi l'IA propose mais ne décide pas ?

Sur du code bancaire critique en production, toute modification automatique non validée est un risque systémique. La boucle de validation (proposition → auto-revue → tests de non-régression → validation humaine) n'est pas de la prudence excessive — c'est le standard de l'industrie. Les recruteurs du secteur financier cherchent activement cette retenue.

---

## Structure du repo

```
bankbridge/
├── README.md
├── docker-compose.yml
├── Makefile
├── docs/
│   ├── ARCHITECTURE.md
│   ├── AI-MODERNIZATION.md
│   ├── SECURITY-RACF.md
│   ├── THREAT-MODEL.md
│   ├── COMPLIANCE.md
│   ├── DATA-LAYER.md
│   └── ROADMAP.md
├── cobol/
│   ├── copybooks/
│   │   ├── ACCOUNT.cpy
│   │   ├── TRANSACTION.cpy
│   │   └── CUSTOMER.cpy
│   ├── src/
│   │   ├── ACCOUNTS-MGT.cbl
│   │   ├── TRANS-BATCH.cbl
│   │   └── EXPORT-JSON.cbl
│   ├── bin/
│   └── Makefile
├── data/
│   └── seed/
├── bridge-api/
│   ├── pom.xml
│   └── src/
├── dashboard/
└── postman/
    └── bankbridge.postman_collection.json
```

---

## Auteur

Projet réalisé dans le cadre d'une transition de carrière vers le développement mainframe, avec ambition d'expatriation au Luxembourg.
Toute remarque, retour technique ou opportunité sont les bienvenus.

**Pierre** · [GitHub](https://github.com/Pierre679717) · [LinkedIn](https://linkedin.com/in/pierre)

> *"Le Terminal et la Plume"*
