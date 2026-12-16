# TP Docker - Niveau 2 : Engineer

Bryand LE - ASRBD EPSI Toulouse

## But
Améliorer le niveau 1 : une image WordPress perso avec un Dockerfile, un healthcheck, une restart policy, une limite de 512 Mo, et les mots de passe dans un fichier `.env`.

J'ai d'abord supprimé les conteneurs du niveau 1 (`docker rm -f web db`). Les volumes sont gardés, donc le site et l'article sont toujours là.

## 1. Fichier .env
```bash
cat > .env << 'EOF'
MYSQL_ROOT_PASSWORD=root123
MYSQL_DATABASE=wordpress
MYSQL_USER=wp
MYSQL_PASSWORD=pass123
WORDPRESS_DB_HOST=db:3306
WORDPRESS_DB_USER=wp
WORDPRESS_DB_PASSWORD=pass123
WORDPRESS_DB_NAME=wordpress
EOF
cp .env .env.example
echo ".env" > ../.gitignore
```
Les mots de passe ne sont plus dans les commandes. Le `.env` est dans le `.gitignore` donc il n'est pas envoyé sur GitHub. Le `.env.example` sert de modèle.

![](screenshots/01-env.png)

## 2. Dockerfile
Je regarde d'abord la version de WordPress pour mettre un tag fixe au lieu de `latest` :
```bash
docker run --rm wordpress grep "wp_version =" /usr/src/wordpress/wp-includes/version.php
```
![](screenshots/02-version.png)

```dockerfile
FROM wordpress:7.2

# curl sert au healthcheck
RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*

# Vérifie toutes les 30 s que le site répond
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
  CMD curl -fsS -o /dev/null http://localhost/ || exit 1

EXPOSE 80
```
J'installe curl pour que le healthcheck puisse tester le site. Si la page ne répond pas 3 fois de suite, le conteneur passe en `unhealthy`.

![](screenshots/03-dockerfile.png)

## 3. Build de l'image
```bash
docker build -t wp-custom .
docker images
```
![](screenshots/04-build.png)

## 4. MySQL
```bash
docker run -d --name db --network wp-net --env-file .env -v db-data:/var/lib/mysql --restart unless-stopped mysql:8.4
```
`--env-file` lit les variables dans le `.env`. `--restart unless-stopped` relance le conteneur s'il plante, sauf si je l'arrête moi-même.

![](screenshots/05-mysql.png)

## 5. WordPress avec mon image
```bash
docker run -d --name web --network wp-net --env-file .env -v wp-data:/var/www/html -p 3000:80 --restart unless-stopped --memory 512m wp-custom
docker ps
```
Au début le statut est `health: starting` :

![](screenshots/06a-health-starting.png)

Puis il passe à `healthy` :

![](screenshots/06-healthy.png)

Le détail du healthcheck (3 tests réussis, ExitCode 0) :
```bash
docker inspect --format '{{json .State.Health}}' web
```
![](screenshots/06b-health-log.png)

## 6. Vérifications
```bash
docker inspect --format 'Health: {{.State.Health.Status}} | Restart: {{.HostConfig.RestartPolicy.Name}} | Memoire: {{.HostConfig.Memory}}' web
docker stats --no-stream web
```
- Health : `healthy`
- Restart : `unless-stopped`
- Mémoire : `536870912` octets = 512 Mo, et `docker stats` affiche bien `512MiB` en limite

![](screenshots/07-verifs.png)

## 7. Test de la restart policy
Je tue le processus principal du conteneur pour simuler un crash :
```bash
docker exec web kill 1
sleep 5
docker ps
docker inspect --format 'Redémarrages: {{.RestartCount}}' web
```
Le conteneur redémarre tout seul et le compteur passe à 1.

![](screenshots/09-restart.png)

## 8. Inspection du réseau
```bash
docker network inspect wp-net
```
Le réseau est en bridge (`172.18.0.0/16`). `db` a l'IP `172.18.0.2` et `web` `172.18.0.3`. WordPress utilise quand même le nom `db`, c'est le DNS de Docker qui fait la traduction.

![](screenshots/10-network-inspect.png)

## 9. Vérification que le .env n'est pas envoyé
```bash
git status -uall
git check-ignore -v niveau2/.env
```
Seuls `.env.example` et `Dockerfile` apparaissent, le `.env` est bloqué par le `.gitignore`.

![](screenshots/12-gitignore.png)

## Erreurs rencontrées

**`$WORDPRESS_VERSION` vide**
Je voulais récupérer la version avec `docker run --rm wordpress sh -c 'echo $WORDPRESS_VERSION'` mais ça renvoie une ligne vide : la variable n'existe plus dans les nouvelles images. J'ai lu la version directement dans le fichier `wp-includes/version.php`.

**`git status` n'affichait pas le détail du dossier**
Il affichait juste `niveau2/`, donc je ne pouvais pas voir si le `.env` était ignoré. Avec `git status -uall` et `git check-ignore` j'ai pu le vérifier.
