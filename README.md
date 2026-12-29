# TP DevOps : Déploiement et préparation des artifacts avec plusieurs dépôts GitHub

**Réalisé par :** Achraf El Badre  
**Module :** DevOps 1, 4AN-GINFO, ENSI (2026/2027)  
**Encadré par :** Pr. KOUISSI Mohamed

Ce dépôt est le point d'entrée du TP. Il orchestre le déploiement des images Docker produites par les dépôts frontend et backend.

## Liens du projet

| Partie | Dépôt GitHub | Image Docker Hub |
|---|---|---|
| Frontend | [frontend-repo](https://github.com/achraf22-dev/frontend-repo) (branche `main`) | [achraf22dev/frontend](https://hub.docker.com/r/achraf22dev/frontend) |
| Backend | [java-maven](https://github.com/achraf22-dev/java-maven/tree/release) (branche `release`) | [achraf22dev/backend](https://hub.docker.com/r/achraf22dev/backend) |
| Déploiement | infra-deploy-repo (ce dépôt) | aucune |

## Architecture

```mermaid
flowchart LR
    F[frontend-repo] -->|build + push| H[(Docker Hub)]
    B[java-maven] -->|build + push| H
    F -.->|déclenche| I[infra-deploy-repo]
    B -.->|déclenche| I
    H -->|docker compose pull| I
    I -->|docker compose up -d| D[frontend + backend + db]
```

1. Un commit est poussé sur GitHub.
2. Jenkins détecte le changement (scan toutes les 5 minutes environ).
3. Le pipeline du dépôt construit l'image Docker et la publie sur Docker Hub.
4. En cas de succès, le pipeline de ce dépôt démarre automatiquement.
5. Il récupère les dernières images et redéploie les conteneurs.

## Contenu de chaque dépôt

| Dépôt | Fichiers principaux | Rôle |
|---|---|---|
| `frontend-repo` | `Dockerfile`, `Jenkinsfile`, `index.html` | Page web servie par nginx |
| `java-maven` | `Dockerfile`, `Jenkinsfile`, `maven/` | Application Java compilée avec Maven |
| `infra-deploy-repo` | `docker-compose.yml`, `Jenkinsfile` | Déploiement de l'ensemble |

### Versionnement des images

Chaque image reçoit deux tags :

- `<branche>-<commit>` : identifie la version exacte du code
- `latest` : dernière version, utilisée pour le déploiement

Les jobs Jenkins sont de type **Multibranch Pipeline**, car ce type de job fournit la variable `BRANCH_NAME` utilisée dans le tag.

### Synchronisation des pipelines

Le `Jenkinsfile` de ce dépôt contient un déclencheur `upstream` : un build réussi de `java-maven/release` ou de `frontend-repo/main` lance le déploiement.

### Gestion des secrets

Aucun mot de passe n'est stocké dans le code. Ils sont enregistrés dans Jenkins :

- `dockerhub-creds` : nom d'utilisateur et token Docker Hub
- `postgres-password` : mot de passe de la base de données

## Résultats

### 1. Jobs Jenkins

Les trois pipelines du TP : `frontend-repo`, `infra-deploy-repo` et `java-maven`.

![Tableau de bord Jenkins](screenshots/01-jenkins-dashboard.png)

### 2. Pipeline frontend

![Pipeline frontend](screenshots/02-pipeline-frontend.png)

### 3. Pipeline backend

![Pipeline backend](screenshots/04-pipeline-backend.png)

### 4. Pipeline de déploiement

La première ligne montre la synchronisation : le déploiement a été lancé par le build n° 6 de `java-maven/release`.

![Pipeline infra](screenshots/03-pipeline-infra.png)

### 5. Images sur Docker Hub

![Docker Hub](screenshots/05-docker-hub.png)

### 6. Conteneurs dans Docker Desktop

![Docker Desktop](screenshots/06-docker-desktop.png)

> Le conteneur `backend` est arrêté, ce qui est normal : `Hello.java` affiche un message puis se termine avec le code 0.

## Lancer le projet en local

Prérequis : Docker et Docker Compose.

```bash
git clone https://github.com/achraf22-dev/infra-deploy-repo.git
cd infra-deploy-repo
cp .env.example .env      # puis modifier le mot de passe
docker compose up -d
```

- Frontend : <http://localhost:8081>
- Message du backend : `docker logs backend`
- Arrêter le projet : `docker compose down`
