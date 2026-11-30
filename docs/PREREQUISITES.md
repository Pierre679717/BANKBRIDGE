# Prérequis

Versions utilisées pour développer BankBridge (relevées en S00).

| Outil | Version | Vérifier avec |
|---|---|---|
| Ubuntu (WSL2) | 24.04 LTS (noble) | `lsb_release -a` |
| GnuCOBOL | 3.1.2.0 | `cobc --version` |
| JDK (OpenJDK) | 21.0.13.1 | `javac -version` |
| Maven | 3.8.7 | `mvn -v` |
| Docker | 29.4.1 | `docker --version` |
| GitHub CLI | 2.106.0 | `gh --version` |

## Installation (Ubuntu)

- **JDK 21** : `sudo apt install openjdk-21-jdk-headless`.
  Le paquet doit être un `jdk` (avec le compilateur `javac`), pas un `jre`.
- **Maven** : `sudo apt install maven`. Spring Boot 3.3 demande Maven 3.6.3 ou plus.
  Le Maven Wrapper (`mvnw`) du projet fixera la version exacte.
- **GitHub CLI** : installer depuis le dépôt officiel `cli.github.com`
  (voir la [documentation officielle](https://github.com/cli/cli/blob/trunk/docs/install_linux.md)).
  Les paquets Ubuntu 2.45.x/2.46.x sont cassés et le snap est déconseillé.

## GnuCOBOL et IBM Enterprise COBOL

Le projet utilise GnuCOBOL sous Linux. Sur un vrai mainframe IBM Z, le compilateur est
IBM Enterprise COBOL pour z/OS, lancé par JCL. Les écarts notables sont signalés dans la documentation.
