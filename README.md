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
## Atelier 2 : Stockage et réseaux

Commandes testées sous Windows PowerShell avec Docker Desktop (`curl.exe` et `${PWD}` sont propres à PowerShell).

Dossiers de l'atelier 2 :
- `atelier2/compteur-volume/` : application Flask avec compteur conservé dans un **volume** (image `monapp:2.0`)
- `atelier2/compteur/` : même application reliée à une base **Redis** (image `monapp:3.0`)
- `atelier2/site/` : page `index.html` pour le test du bind mount
- `atelier2/captures/` : captures des résultats

### Partie 1 : compteur conservé dans un volume

```
cd atelier2\compteur-volume
docker build -t monapp:2.0 .
docker volume create compteur
docker run -d --name web -p 8080:5000 -v compteur:/data monapp:2.0
curl.exe http://localhost:8080
curl.exe http://localhost:8080
```

On supprime le conteneur puis on le recrée : le compteur continue, car le fichier est dans le volume et non dans le conteneur.

```
docker rm -f web
docker run -d --name web -p 8080:5000 -v compteur:/data monapp:2.0
curl.exe http://localhost:8080
```

Deuxième conteneur branché sur le même volume (le numéro de visite continue) :

```
docker run -d --name web2 -p 8081:5000 -v compteur:/data monapp:2.0
curl.exe http://localhost:8081
```

Lecture du volume depuis un conteneur temporaire :

```
docker rm -f web web2
docker run --rm -v compteur:/data alpine:3.20 cat /data/compteur.txt
```

![Partie 1](atelier2/captures/01-partie1-volume.png)

### Partie 2 : bind mount (dossier du poste)

```
cd ..
docker run -d --name site -p 8082:80 -v "${PWD}/site:/usr/share/nginx/html" nginx:alpine
```

Après modification de `site/index.html`, actualiser `http://localhost:8082` : la modification apparaît sans rebuild, car nginx lit directement le dossier du poste.

![Bind mount](atelier2/captures/02-bind-mount.png)

Mode lecture seule (`:ro`) :

```
docker rm -f site
docker run -d --name site -p 8082:80 -v "${PWD}/site:/usr/share/nginx/html:ro" nginx:alpine
docker exec site touch /usr/share/nginx/html/test.html
```

Résultat : `Read-only file system`.

![Lecture seule](atelier2/captures/03-readonly.png)

### Partie 3 : réseau et noms de conteneurs

```
docker rm -f site
docker run -d --name a1 alpine:3.20 sleep 3600
docker exec a1 hostname -i
docker run --rm alpine:3.20 ping -c 2 a1
docker run --rm alpine:3.20 ping -c 2 <IP de a1>
```

Sur le réseau par défaut, le ping par nom échoue (pas de DNS) ; par adresse IP il fonctionne.

![Ping par défaut](atelier2/captures/04-ping-defaut.png)

```
docker network create tpnet
docker run -d --name a2 --network tpnet alpine:3.20 sleep 3600
docker run --rm --network tpnet alpine:3.20 ping -c 2 a2
```

Sur un réseau créé avec `docker network create`, Docker fournit un DNS : le nom `a2` fonctionne.

![tpnet](atelier2/captures/05-tpnet.png)

### Partie 4 : application reliée à Redis

```
docker rm -f a1 a2
docker network rm tpnet
cd compteur
docker build -t monapp:3.0 .
docker network create backnet
docker volume create redis-data
docker run -d --name redis --network backnet -v redis-data:/data redis:7-alpine redis-server --appendonly yes
docker run -d --name web --network backnet -p 8080:5000 -e REDIS_HOST=redis monapp:3.0
docker ps
curl.exe http://localhost:8080
curl.exe http://localhost:8080
```

L'application trouve Redis par son nom (`REDIS_HOST=redis`), traduit en adresse IP par le DNS de Docker sur `backnet`. Le port de Redis n'est pas publié (pas d'option `-p`) : seul le conteneur `web` peut lui parler.

![Build Redis](atelier2/captures/06-build-redis.png)

Test de persistance : on supprime Redis puis on le recrée avec le même volume, le compteur continue.

```
docker rm -f redis
docker run -d --name redis --network backnet -v redis-data:/data redis:7-alpine redis-server --appendonly yes
curl.exe http://localhost:8080
```

### Nettoyage

```
docker rm -f web redis
docker network rm backnet
docker volume rm compteur redis-data
docker volume ls
```

![Redis et nettoyage](atelier2/captures/07-redis-et-nettoyage.png)
