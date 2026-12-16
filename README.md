# TP Docker – Niveau 1 : WordPress + MySQL en CLI

**Auteur :** Bryand LE – Bac+3 ASRBD, EPSI Toulouse
**Environnement :** Windows 11 · WSL 2 (Ubuntu) · Docker Desktop

## Objectif
Déployer WordPress et MySQL dans deux conteneurs reliés par un réseau Docker dédié, avec un volume par service pour persister les données, puis prouver que les données survivent à la suppression des conteneurs.

## Architecture
```
Navigateur ──(localhost:3000)──> [web : wordpress] ──(db:3306)──> [db : mysql:8.4]
                                       │                               │
                                  volume wp-data                  volume db-data
                    └──────────── réseau bridge wp-net ────────────┘
```
MySQL n'a **aucun port publié** sur l'hôte : il n'est joignable que depuis le réseau `wp-net`.

---

## 0. Initialisation du projet
```bash
mkdir -p ~/tp-docker/screenshots && cd ~/tp-docker
git init -b main
touch README.md
ls -la
```
![](screenshots/00-init.png)

## 1. Création du réseau dédié
```bash
docker network create wp-net
docker network ls
```
Un réseau bridge dédié permet aux conteneurs de se joindre **par leur nom** grâce au DNS interne de Docker. Par défaut, un conteneur est isolé des autres.

![](screenshots/01-reseau.png)

## 2. Création des volumes
```bash
docker volume create db-data
docker volume create wp-data
docker volume ls
```
`db-data` stocke la base MySQL et `wp-data` les fichiers WordPress (thèmes, extensions, médias). Les volumes sont indépendants du cycle de vie des conteneurs.

![](screenshots/02-volumes.png)

## 3. Lancement de MySQL
```bash
docker run -d --name db --network wp-net \
  -e MYSQL_ROOT_PASSWORD=root123 \
  -e MYSQL_DATABASE=wordpress \
  -e MYSQL_USER=wp \
  -e MYSQL_PASSWORD=pass123 \
  -v db-data:/var/lib/mysql \
  mysql:8.4
```
| Option | Rôle |
|---|---|
| `-d` | lancement en arrière-plan |
| `--name db` | nom du conteneur, utilisé comme nom DNS sur le réseau |
| `--network wp-net` | rattachement au réseau dédié |
| `-e ...` | mot de passe root, base `wordpress` et utilisateur `wp` créés au premier démarrage |
| `-v db-data:/var/lib/mysql` | persistance des données MySQL |
| `mysql:8.4` | image officielle avec un tag fixe (pas `latest`) |

L'image n'étant pas présente localement, Docker la télécharge depuis Docker Hub (`pull`).

![](screenshots/03-mysql-run.png)

```bash
docker logs -f db
```
![](screenshots/04-mysql-logs.png)

On attend la ligne `ready for connections ... port: 3306`. Le premier `ready for connections ... port: 0` correspond à un **serveur temporaire** qui crée la base `wordpress` et l'utilisateur `wp`, puis s'arrête. Le vrai serveur démarre ensuite sur le port 3306. Les lignes `[Warning]` (certificat auto-signé, `pid-file`) sont normales et non bloquantes.

![](screenshots/04b-mysql-ready.png)

## 4. Lancement de WordPress
```bash
docker run -d --name web --network wp-net \
  -e WORDPRESS_DB_HOST=db:3306 \
  -e WORDPRESS_DB_USER=wp \
  -e WORDPRESS_DB_PASSWORD=pass123 \
  -e WORDPRESS_DB_NAME=wordpress \
  -v wp-data:/var/www/html \
  -p 3000:80 \
  wordpress
```
- `WORDPRESS_DB_HOST=db:3306` : WordPress joint MySQL **par son nom** `db`, que Docker résout en adresse IP sur `wp-net`.
- `-v wp-data:/var/www/html` : volume propre à WordPress.
- `-p 3000:80` : le port 3000 de l'hôte est redirigé vers le port 80 du conteneur.

![](screenshots/05-wordpress-run.png)

```bash
docker ps
```
`web` expose `0.0.0.0:3000->80/tcp`, tandis que `db` n'affiche que `3306/tcp` : le port n'est pas publié sur l'hôte.

![](screenshots/06-docker-ps.png)

## 5. Installation de WordPress
Ouverture de http://localhost:3000, choix de la langue, création du site et du compte administrateur.

![](screenshots/07-wp-langue.png)
![](screenshots/08-wp-install.png)
![](screenshots/08b-wp-site.png)
![](screenshots/09-wp-dashboard.png)

## 6. Création d'un article
Article « GTA VI gratuit pour noel » publié depuis l'administration.

![](screenshots/10-article-publie.png)

## 7. Arrêt et suppression des conteneurs
```bash
docker stop web db
docker rm web db
docker ps -a
```
Les conteneurs `web` et `db` n'existent plus (seul reste un ancien conteneur de test `hello-world`).

![](screenshots/12-suppression.png)

```bash
docker volume ls
```
Les volumes `db-data` et `wp-data` sont toujours présents.

![](screenshots/13-volumes-toujours-la.png)

## 8. Relance et vérification de la persistance
```bash
docker run -d --name db --network wp-net -e MYSQL_ROOT_PASSWORD=root123 -e MYSQL_DATABASE=wordpress -e MYSQL_USER=wp -e MYSQL_PASSWORD=pass123 -v db-data:/var/lib/mysql mysql:8.4
docker run -d --name web --network wp-net -e WORDPRESS_DB_HOST=db:3306 -e WORDPRESS_DB_USER=wp -e WORDPRESS_DB_PASSWORD=pass123 -e WORDPRESS_DB_NAME=wordpress -v wp-data:/var/www/html -p 3000:80 wordpress
docker ps
```
![](screenshots/14-relance.png)

**Résultat :** WordPress ne redemande pas l'installation et l'article est toujours présent. Les nouveaux conteneurs ont retrouvé les données grâce aux volumes.

![](screenshots/15-article-persistant.png)

---

## Erreurs rencontrées

### 1. `Docker Desktop - WSL is unresponsive`
**Symptôme :** Docker Desktop ne démarre pas (`DockerDesktop/Wsl/CommandTimedOut` sur `wsl --version`) et `wsl --shutdown` reste bloqué.
**Cause :** le service Windows `WSLService` n'existait pas (`sc.exe queryex WSLService` → erreur 1060) : WSL n'était pas correctement installé.
**Correction :** téléchargement et installation du `.msi` WSL depuis github.com/microsoft/WSL/releases, puis installation d'Ubuntu (`wsl --install -d Ubuntu --web-download`).

### 2. `Wsl/CallMsi/Install/REGDB_E_CLASSNOTREG` (« Classe non enregistrée »)
**Cause :** les commandes étaient lancées dans **Windows PowerShell (x86)**, la version 32 bits, qui ne voit pas les bons composants système.
**Correction :** utilisation de PowerShell 64 bits (vérification avec `[Environment]::Is64BitProcess` → `True`).

### 3. Téléchargement du `.msi` interrompu
**Symptôme :** `Invoke-WebRequest : Une connexion établie a été abandonnée par un logiciel de votre ordinateur hôte`.
**Cause :** `Invoke-WebRequest` (PowerShell 5.1) est lent et fragile sur un fichier de 350 Mo ; l'installation a été lancée sur un fichier incomplet.
**Correction :** téléchargement avec `curl.exe -L --retry 3`, vérification de la taille, puis installation.

### 4. `The command 'docker' could not be found in this WSL 2 distro`
**Cause :** l'intégration WSL n'était pas activée pour Ubuntu dans Docker Desktop, et Docker Desktop n'avait pas été relancé après `wsl --shutdown`.
**Correction :** activation de l'intégration Ubuntu (Settings > Resources > WSL integration), puis redémarrage complet de Docker Desktop.

### 5. `docket: command not found`
**Cause :** faute de frappe (`docket` au lieu de `docker`). Visible sur la capture de l'étape 1.
**Correction :** `docker network ls`.

### 6. `docker: unknown command: docker ls`
**Cause :** `ls` n'est pas une commande de premier niveau de Docker. Visible sur la capture de l'étape 4.
**Correction :** `docker ps` pour les conteneurs.

### 7. `docker: unknown command: docker volume ps`
**Cause :** `ps` existe pour les conteneurs, pas pour les volumes, réseaux ou images, qui utilisent `ls`. Visible sur la capture de l'étape 7.
**Correction :** `docker volume ls`.

---

## Conclusion
- Le **réseau dédié** permet la communication par nom (`db`) sans connaître d'adresse IP.
- MySQL n'est **pas exposé** sur l'hôte : seul WordPress l'est, sur le port 3000.
- Les **volumes** rendent les conteneurs jetables : on peut les supprimer et les recréer sans perte de données.

> ⚠️ Les mots de passe sont en clair dans les commandes pour ce niveau. Ils seront déplacés dans un fichier `.env` au niveau 2.
