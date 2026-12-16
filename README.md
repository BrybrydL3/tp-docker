# TP Docker - Niveau 1 : WordPress + MySQL en CLI

Bryand LE - ASRBD EPSI Toulouse
Environnement : Windows 11, WSL2 (Ubuntu), Docker Desktop

Niveaux : Niveau 1 (cette page) · [Niveau 2](niveau2/README.md) · [Niveau 3](niveau3/README.md)

## But du TP
Lancer WordPress et MySQL dans deux conteneurs sur un réseau Docker, avec des volumes, puis vérifier que les données restent après suppression des conteneurs.

## Initialisation
```bash
mkdir -p ~/tp-docker/screenshots && cd ~/tp-docker
git init -b main
touch README.md
```
![](screenshots/00-init.png)

## 1. Réseau
```bash
docker network create wp-net
docker network ls
```
Le réseau permet à WordPress de trouver MySQL avec son nom (`db`) au lieu de son IP.

![](screenshots/01-reseau.png)

## 2. Volumes
```bash
docker volume create db-data
docker volume create wp-data
docker volume ls
```
Un volume pour la base, un pour les fichiers WordPress. Ils ne sont pas supprimés avec les conteneurs.

![](screenshots/02-volumes.png)

## 3. MySQL
```bash
docker run -d --name db --network wp-net -e MYSQL_ROOT_PASSWORD=root123 -e MYSQL_DATABASE=wordpress -e MYSQL_USER=wp -e MYSQL_PASSWORD=pass123 -v db-data:/var/lib/mysql mysql:8.4
```
L'image n'était pas en local donc Docker l'a téléchargée. Les variables `-e` créent la base et l'utilisateur au premier lancement.

![](screenshots/03-mysql-run.png)

```bash
docker logs -f db
```
J'attends `ready for connections ... port: 3306` avant de lancer WordPress.

![](screenshots/04-mysql-logs.png)

![](screenshots/04b-mysql-ready.png)

## 4. WordPress
```bash
docker run -d --name web --network wp-net -e WORDPRESS_DB_HOST=db:3306 -e WORDPRESS_DB_USER=wp -e WORDPRESS_DB_PASSWORD=pass123 -e WORDPRESS_DB_NAME=wordpress -v wp-data:/var/www/html -p 3000:80 wordpress
```
`-p 3000:80` rend le site accessible sur http://localhost:3000. MySQL n'a pas de `-p`, il n'est accessible que depuis le réseau Docker.

![](screenshots/05-wordpress-run.png)

```bash
docker ps
```
![](screenshots/06-docker-ps.png)

## 5. Installation de WordPress
![](screenshots/07-wp-langue.png)

![](screenshots/08-wp-install.png)

![](screenshots/08b-wp-site.png)

![](screenshots/09-wp-dashboard.png)

## 6. Création d'un article
![](screenshots/10-article-publie.png)

## 7. Suppression des conteneurs
```bash
docker stop web db
docker rm web db
docker ps -a
```
![](screenshots/12-suppression.png)

```bash
docker volume ls
```
Les volumes sont toujours là.

![](screenshots/13-volumes-toujours-la.png)

## 8. Relance
Je relance les deux mêmes `docker run` qu'aux étapes 3 et 4.

![](screenshots/14-relance.png)

WordPress ne redemande pas l'installation et l'article est toujours là, donc les volumes ont bien gardé les données.

![](screenshots/15-article-persistant.png)

## Erreurs rencontrées

**1. Docker Desktop : "WSL is unresponsive"**
Docker ne démarrait pas. Le service `WSLService` n'existait pas, WSL était mal installé. J'ai réinstallé WSL avec le `.msi` de GitHub puis installé Ubuntu.

**2. `REGDB_E_CLASSNOTREG` pendant l'installation de WSL**
J'étais dans PowerShell (x86), la version 32 bits. Avec PowerShell 64 bits ça a marché.

**3. Téléchargement du .msi coupé avec `Invoke-WebRequest`**
Le fichier fait 350 Mo et la connexion a été coupée. Je l'ai retéléchargé avec `curl.exe`.

**4. "The command 'docker' could not be found in this WSL 2 distro"**
L'intégration WSL n'était pas activée pour Ubuntu. Je l'ai activée dans les paramètres de Docker Desktop et j'ai redémarré Docker.

**5. `docket: command not found`**
Faute de frappe (étape 1).

**6. `docker ls`** et **7. `docker volume ps`**
Mauvaises commandes. Il faut `docker ps` pour les conteneurs et `docker volume ls` pour les volumes.

## Conclusion
Les conteneurs peuvent être supprimés sans perdre les données grâce aux volumes, et le réseau dédié permet aux conteneurs de communiquer par leur nom.
