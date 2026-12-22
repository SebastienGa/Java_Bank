# Java_Bank

Application bancaire portfolio : backend Java 25 / Spring Boot 3.5 en **architecture hexagonale**, frontend React 19 (Vite), base Postgres Neon. Données de démo fictives (Alice Martin, Bob Durand, Chloé Bernard).

Sert aussi de terrain d'essai aux agents IA de **Chronos** (`C:\ClaudeSeb\projets\chronos`, slug `java-ia-bank`) : suivi des tickets sur le board monday.com « Java IA Bank », vélocité, rapports Sonar et TU, et Javadoc écrite par `agent_java_docs`.

## Structure
- `backend/` : `com.galampoix.bank` découpé en `domain` (modèle, exceptions métier), `application` (use cases, ports `out`), `infrastructure` (`web`, `persistence`, `config`). Migrations Flyway dans `src/main/resources/db/migration`.
- `frontend/` : React + Vite (`npm run build`). Le README parle d'Angular, c'est obsolète.
- `.github/workflows/ci.yml` : `mvn -B verify` + JaCoCo à chaque PR et push sur `main`. Sur `main`, le résumé des tests est poussé sur la branche orpheline `ci-reports` (`latest.json`), lu par Chronos.

## Conventions de code
- **Aucune Javadoc** écrite à la main : réservée à l'agent `agent_java_docs` de Chronos.
- Montants en `long ...Centimes`, pas de type `Money`.
- Exceptions métier dans `domain.exception`, traduites en HTTP par un seul `@RestControllerAdvice` (`infrastructure.web.AccountExceptionHandler`).
- Agrégations pour l'API faites au contrôleur en composant des use cases. Ports de sortie : ajouter un `findByXxxId` plutôt que filtrer un `findAll()`.

## Pièges
- **Le profil `local` pointe vers la vraie base Neon partagée**, pas une base jetable : lancer l'app avec ce profil applique les migrations Flyway pour de vrai (certaines sont destructives). Demander avant.
- `application-local.properties` (identifiants Neon) est hors de git : ne jamais le versionner ni l'afficher.
- **JDK 25** : le `java` par défaut du PC est le 21. Avant Maven : `export JAVA_HOME="/c/Program Files/Java/jdk-25.0.4"; export PATH="$JAVA_HOME/bin:$PATH"`.
- Seed : UUID déterministes (comptes `11111111-…`, clients `a0000000-…-00000000000N`, prêts `b0000000-…`).

## Historique
Copié le 16/12/2026 depuis `C:\Users\SebastienGalampoix\IdeaProjects\Java_Bank` pour centraliser les projets dans `C:\ClaudeSeb`. L'original reste en place jusqu'à vérification.
