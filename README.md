# CICD Demo

Pipeline GitLab CI/CD qui compile une petite application Go, construit son image Docker et la pousse dans le GitLab Container Registry.

## Fichiers

| Fichier | Rôle |
|---|---|
| `.gitlab-ci.yml` | Définition du pipeline |
| `Dockerfile` | Image de l'application (multi-stage) |
| `main.go` | Serveur HTTP sur le port 8080 : `/`, `/healthz`, `/liveness` |

## Pipeline

| Stage | Job | Rôle |
|---|---|---|
| build | `build1` | Job de démonstration |
| build | `environment echoes` | Affiche l'utilisateur, le dossier et les variables du runner |
| build | `build image` | Construit et pousse l'image Docker |
| build | `build app` | Compile `main.go` ; le binaire `app` est un artifact conservé 1 heure |
| test | `test1` | Job de démonstration, lancé si tout le stage build réussit |

## Variables d'environnement

Aucune variable à configurer : GitLab fournit automatiquement les variables `CI_*`.

| Variable | Contenu |
|---|---|
| `CI_REGISTRY` | Adresse du registry |
| `CI_REGISTRY_USER` / `CI_REGISTRY_PASSWORD` | Identifiants temporaires du job |
| `CI_REGISTRY_IMAGE` | Adresse du registry pour ce projet |
| `CI_COMMIT_REF_SLUG` | Nom de la branche, normalisé |
| `CI_COMMIT_SHA` | Identifiant du commit |
| `IMAGE` | Définie dans le job : nom complet de l'image |

## Reproduire

1. Pousser ces fichiers sur la branche `main` d'un projet GitLab.
2. Suivre l'exécution dans **Build > Pipelines**.
3. Voir l'image dans **Deploy > Container Registry**.

Lancer l'image en local (après `docker login registry.gitlab.com` si le projet est privé) :

```bash
docker run --rm -p 8080:8080 <URL_DE_L_IMAGE>
curl http://localhost:8080/healthz
```

## Résultats

- Image dans le registry : `À COMPLÉTER`
- Runner utilisé par `build1` : `À COMPLÉTER`
- Runner utilisé par `test1` : `À COMPLÉTER`
- Captures d'écran : dossier `screenshots/`
