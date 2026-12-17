# Ateliers Docker

Livrable individuel : Atelier 1 (Construire et publier ses propres images) et Atelier 2 (Stockage et réseaux).

Commandes testées sous Windows (Invite de commandes) avec Docker Desktop.

## Structure du dépôt

```
atelier1/
  app/        Application Flask (Dockerfile, app.py, requirements.txt, .dockerignore)
  ping/       Démonstration ENTRYPOINT / CMD
  couches/    Comparaison de deux Dockerfiles (3 RUN séparés ou 1 seul RUN)
  go/         Build multi-stage d'un petit serveur Go
  captures/   Captures d'écran des résultats
atelier2/     (à venir)
```

---

## Atelier 1 : Construire et publier ses propres images

### Image publiée sur Docker Hub

- Lien : https://hub.docker.com/r/douaa22/monapp
- Tags : `1.0` et `1.1`
- Récupérer et lancer l'image :

```
docker pull douaa22/monapp:1.1
docker run -d --name hub -p 8082:5000 douaa22/monapp:1.1
curl http://localhost:8082
docker rm -f hub
```

![Docker Hub](atelier1/captures/dockerhub.png)

### 1. `app` : application Flask

Le Dockerfile copie d'abord `requirements.txt` et installe les dépendances, puis copie le reste du code. Ainsi, `pip install` reste en cache tant que `requirements.txt` ne change pas. Le fichier `.dockerignore` exclut `.git`, `__pycache__`, `*.pyc` et `.env` du contexte de build.

```
cd atelier1\app
docker build -t monapp:1.0 .
docker run -d --name web1 -p 8080:5000 monapp:1.0
curl http://localhost:8080
docker ps
docker rm -f web1
```

Résultat attendu : `Hello depuis le conteneur <id> (version ...)`. L'identifiant affiché est le CONTAINER ID du conteneur.

Note : le Dockerfile du dépôt contient `ENV APP_VERSION=1.1`, qui correspond au tag `1.1`. Le tag `1.0` a été construit avec `APP_VERSION=1.0`.

![app](atelier1/captures/app.png)

### 2. `ping` : ENTRYPOINT et CMD

`ENTRYPOINT ["ping", "-c", "3"]` fixe le programme lancé ; `CMD ["127.0.0.1"]` fournit l'argument par défaut, que l'on peut remplacer.

```
cd atelier1\ping
docker build -t monping .
docker run --rm monping
docker run --rm monping 8.8.8.8
docker run --rm --entrypoint echo monping salut
```

| Commande | Effet |
| --- | --- |
| `docker run --rm monping` | `ping -c 3 127.0.0.1` |
| `docker run --rm monping 8.8.8.8` | CMD remplacé : `ping -c 3 8.8.8.8` |
| `docker run --rm --entrypoint echo monping salut` | ENTRYPOINT remplacé : `echo salut` |

![ping](atelier1/captures/ping.png)

### 3. `couches` : un seul RUN contre plusieurs RUN

`Dockerfile.trois` utilise trois instructions `RUN` (la suppression du cache apt arrive trop tard et ne libère pas d'espace). `Dockerfile.un` regroupe les trois commandes dans un seul `RUN`.

```
cd atelier1\couches
docker build -f Dockerfile.trois -t couches:trois .
docker build -f Dockerfile.un -t couches:un .
docker images couches
docker history couches:trois
docker run --rm couches:un
```

| Image | Taille |
| --- | --- |
| `couches:trois` | 165 MB |
| `couches:un` | 130 MB |

![couches](atelier1/captures/couches.png)

Remarque : sur certains réseaux, `apt-get update` échoue avec une erreur `403 Forbidden` (accès HTTP bloqué vers les serveurs Debian). Changer de réseau (partage de connexion, VPN) règle le problème.

### 4. `go` : build multi-stage

Le premier stage (`golang:1.22-alpine`) compile le programme. Le second stage (`alpine:3.20`) ne reçoit que l'exécutable compilé via `COPY --from=build`. L'image finale ne contient donc pas le compilateur Go.

```
cd atelier1\go
docker build -t monapp-go:1.0 .
docker run -d --name go1 -p 8083:8080 monapp-go:1.0
curl http://localhost:8083
docker images monapp-go
docker rm -f go1
```

Taille de l'image finale : 7,67 MB (contre plusieurs centaines de MB pour une image basée sur `golang`).

![go](atelier1/captures/go.png)

---

