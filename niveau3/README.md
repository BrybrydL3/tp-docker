# TP Docker - Niveau 3 : Architect

Bryand LE - ASRBD EPSI Toulouse

## But
Décrire toute la stack (MySQL, WordPress, phpMyAdmin) dans un seul `docker-compose.yml`, la lancer et l'arrêter avec `docker compose up` / `down`. phpMyAdmin sur le port 8081 et MySQL sans port publié sur l'hôte.

J'ai supprimé les conteneurs du niveau 2 et copié le `.env` du niveau 2 dans ce dossier.

## 1. docker-compose.yml
```yaml
services:
  db:
    image: mysql:8.4
    env_file: .env
    volumes:
      - db-data:/var/lib/mysql
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
    # pas de "ports" : MySQL n'est pas accessible depuis l'hôte

  wordpress:
    build: ../niveau2
    image: wp-custom
    env_file: .env
    ports:
      - "3000:80"
    volumes:
      - wp-data:/var/www/html
    restart: unless-stopped
    mem_limit: 512m
    depends_on:
      db:
        condition: service_healthy

  phpmyadmin:
    image: phpmyadmin:5.2
    environment:
      PMA_HOST: db
    ports:
      - "8081:80"
    restart: unless-stopped
    depends_on:
      - db

volumes:
  db-data:
    external: true
  wp-data:
    external: true
```
- `build: ../niveau2` : je réutilise le Dockerfile du niveau 2 (healthcheck).
- `mem_limit` et `restart` : mêmes réglages qu'au niveau 2.
- `depends_on` avec `service_healthy` : WordPress attend que MySQL soit prêt avant de démarrer.
- `external: true` : je réutilise les volumes des niveaux précédents, donc mon article est toujours là.
- `db` n'a pas de `ports`.

## 2. Vérification du fichier
```bash
docker compose config
```
Affiche la config finale avec les variables du `.env` remplacées. Pas d'erreur.

![](screenshots/02-config.png)

## 3. Lancement
```bash
docker compose up -d --build
docker compose ps
```
Compose crée le réseau `niveau3_default`, construit l'image, attend que `db` soit `Healthy`, puis lance WordPress et phpMyAdmin.

![](screenshots/03-up.png)

## 4. phpMyAdmin (port 8081)
Connexion sur http://localhost:8081 avec l'utilisateur `wp`.

![](screenshots/05-phpmyadmin-login.png)

phpMyAdmin se connecte au serveur `db` par le réseau Docker (utilisateur `wp@172.19.0.3`, donc sur le réseau `niveau3_default`).

![](screenshots/06-phpmyadmin.png)

Dans la table `wp_posts` on retrouve mon article (ID 6). La ligne ID 8 avec le même titre est une révision que WordPress crée automatiquement.

![](screenshots/07-phpmyadmin-posts.png)

## 5. MySQL non exposé
```bash
docker compose port wordpress 80
docker compose port db 3306
timeout 3 bash -c '</dev/tcp/localhost/3306' && echo "3306 OUVERT" || echo "3306 FERMÉ depuis l'hôte"
timeout 3 bash -c '</dev/tcp/localhost/3000' && echo "3000 OUVERT" || echo "3000 FERMÉ"
```
WordPress est publié sur `0.0.0.0:3000`, MySQL n'a rien (`:0`) et la connexion depuis l'hôte est refusée. Il n'est accessible que par les autres conteneurs.

![](screenshots/08-mysql-pas-expose.png)

## 6. Arrêt et relance
```bash
docker compose down
docker compose ps
docker volume ls
```
`down` supprime les conteneurs et le réseau, mais pas les volumes.

![](screenshots/09-down.png)

```bash
docker compose up -d
docker compose ps
```
Tout redémarre avec une seule commande et l'article est toujours sur le site.

![](screenshots/10-relance.png)

## 7. Le .env reste privé
```bash
git status -uall
```
```
.gitignore
niveau2/.env.example
niveau2/Dockerfile
niveau3/.env.example
niveau3/docker-compose.yml
```
Aucun `.env` n'apparaît.

## Erreurs / remarques

**`docker compose port db 3306` renvoie `:0`**
Je ne comprenais pas le résultat. `:0` veut dire qu'il n'y a pas de port publié. Pour le prouver j'ai comparé avec WordPress et testé la connexion sur le port 3306 depuis l'hôte, qui est refusée.

**Bandeau jaune dans phpMyAdmin (stockage de configurations)**
C'est un avertissement normal, il concerne des fonctions avancées de phpMyAdmin qui ne sont pas utiles ici.

## Conclusion
Avec Compose, ce que je faisais en plusieurs commandes au niveau 1 et 2 se fait avec `docker compose up -d`, et tout s'arrête avec `docker compose down`.
