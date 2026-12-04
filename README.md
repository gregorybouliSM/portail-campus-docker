# Portail du campus – Devoir pratique Docker Compose (INGE4 SRT)

**Groupe :** 08
**Membres :** Bouli Onanda Gregory Leger, *(nom 2)*, *(nom 3)* — *à compléter*

Déploiement d'un portail de campus avec Docker Compose : un reverse proxy Nginx (`gateway`) répartit les requêtes entre deux serveurs web (`web-a`, `web-b`) construits à partir de la même image, et donne accès à Adminer pour consulter une base MariaDB (`db`).

## 1. Architecture

![Architecture](docs/architecture.png)

| Service | Rôle | Réseaux |
|---|---|---|
| `gateway` | Nginx 1.27 : reçoit tout, route selon le nom d'hôte, répartit le portail entre web-a et web-b. Seul service qui publie un port (`127.0.0.1:8080:80`). | web_net, admin_net |
| `web-a`, `web-b` | Deux conteneurs de l'image `portail-campus:1.0` (construite par `web-a`, réutilisée par `web-b`), chacun avec son nom d'hôte, annoncé dans `X-Served-By`. | web_net |
| `adminer` | Adminer 4.8.1, interface web vers MariaDB. | admin_net, data_net |
| `db` | MariaDB 11.4, base `campus`, utilisateur `campus_user`, volume `db_data`, contrôle de santé. | data_net |

Adminer est le seul service qui partage un réseau avec MariaDB : `gateway` et `db` ne partagent aucun réseau.

## 2. Démarrage

```powershell
copy .env.example .env        # puis adapter GROUPE et les mots de passe
docker compose config
docker compose build web-a
docker compose up -d
docker compose ps
docker compose exec gateway nginx -t
```

Sur une copie neuve du dépôt, on peut aussi lancer directement `docker compose up -d --build`.

| Adresse | Résultat |
|---|---|
| http://localhost:8080/ | Page « Portail du campus – Groupe 08 » et en-tête `X-Served-By` (web-a ou web-b) |
| http://db.localhost:8080/ | Connexion Adminer (système MySQL, serveur `db`, utilisateur `campus_user`, base `campus`) |
| http://localhost:8080/sante | HTTP 200 et texte `OK`, renvoyés par le proxy |

Si `db.localhost` ne s'ouvre pas, ajouter `127.0.0.1 db.localhost` au fichier hosts, ou tester le routage avec `curl.exe -i -H "Host: db.localhost" http://127.0.0.1:8080/`.

## 3. Tests

### Test A – Construction et accès

```powershell
docker compose up -d
docker compose ps
docker compose exec gateway nginx -t
docker compose images web-a web-b
```

**Résultat observé :**
- Les cinq services sont démarrés (`gateway`, `adminer`, `db`, `web-a`, `web-b`) et `db` est **healthy**. Seul `gateway` affiche un port publié : `127.0.0.1:8080->80/tcp`.
- `nginx -t` répond « syntax is ok » et « test is successful ».
- `web-a` et `web-b` utilisent la même image `portail-campus:1.0`, avec le **même IMAGE ID : `5ace14c9c3b1`**.
- Les trois adresses fonctionnent : portail (Groupe 08), `/sante` (`OK`) et écran de connexion Adminer.

![Démarrage et ps](docs/captures/test-a-1-demarrage-ps.jpg)
![Images et nginx -t](docs/captures/test-a-2-images-et-nginx-t.jpg)
![Portail](docs/captures/test-a-3-portail.jpg)
![Santé](docs/captures/test-a-4-sante.jpg)
![Adminer](docs/captures/test-a-5-adminer.jpg)

**Ce que ça prouve :** le projet démarre avec une seule commande, MariaDB est en bonne santé, et les deux serveurs web sont bien construits à partir d'une seule et même image.

### Test B – Répartition de charge

```powershell
1..10 | ForEach-Object { curl.exe -si http://localhost:8080/ | Select-String "x-served-by" }
docker compose logs gateway
```

**Résultat observé :** les dix requêtes reçoivent `X-Served-By` en alternance : `web-b`, `web-a`, `web-b`, `web-a`, etc. (cinq réponses de chaque). Dans les journaux de `gateway`, chaque ligne indique l'hôte, le chemin, le code HTTP et le serveur utilisé : `upstream=172.18.0.3:80` (web-b) et `upstream=172.18.0.2:80` (web-a) alternent. Les requêtes vers `db.localhost` apparaissent avec `upstream=172.20.0.2:8080` (Adminer).

![Dix requêtes](docs/captures/test-b-1-requetes.jpg)
![Logs de gateway](docs/captures/test-b-2-logs-gateway.jpg)
![Logs : routage portail et Adminer](docs/captures/test-b-3-logs-routage.jpg)

**Ce que ça prouve :** le proxy répartit les requêtes entre web-a et web-b, et route `db.localhost` vers Adminer. Les journaux permettent de retrouver le serveur qui a répondu.

### Test C – Réseaux et ports

```powershell
docker network inspect portail-campus_web_net
docker network inspect portail-campus_admin_net
docker network inspect portail-campus_data_net
```

**Résultat observé :**

| Réseau | Membres (adresse IPv4) |
|---|---|
| `portail-campus_web_net` (172.18.0.0/16) | gateway (172.18.0.4), web-a (172.18.0.2), web-b (172.18.0.3) |
| `portail-campus_admin_net` (172.20.0.0/16) | gateway (172.20.0.3), adminer (172.20.0.2) |
| `portail-campus_data_net` (172.19.0.0/16) | db (172.19.0.2), adminer (172.19.0.3) |

`gateway` n'apparaît que dans web_net et admin_net, `db` uniquement dans data_net : ils ne partagent aucun réseau. Seul `gateway` publie un port (`127.0.0.1:8080->80/tcp`, voir le test A).

![web_net](docs/captures/test-c-1-web-net.jpg)
![web_net : labels et gateway](docs/captures/test-c-2-web-net-labels.jpg)
![web_net : membres](docs/captures/test-c-3-web-net-membres.jpg)
![admin_net](docs/captures/test-c-4-admin-net.jpg)
![admin_net : labels et gateway](docs/captures/test-c-5-admin-net-labels.jpg)
![admin_net : membres](docs/captures/test-c-6-admin-net-membres.jpg)
![data_net](docs/captures/test-c-7-data-net.jpg)
![data_net : membres](docs/captures/test-c-8-data-net-membres.jpg)

**Ce que ça prouve :** chaque réseau contient exactement les services prévus. Le proxy ne peut pas joindre la base directement, car elle n'est accessible que via Adminer sur `data_net`.

### Test D – Panne d'un serveur web

```powershell
docker compose stop web-a
1..5 | ForEach-Object { curl.exe -si http://localhost:8080/ | Select-String "HTTP/|x-served-by" }
docker compose start web-a
1..6 | ForEach-Object { curl.exe -si http://localhost:8080/ | Select-String "x-served-by" }
```

**Résultat observé :** après l'arrêt de `web-a`, les cinq requêtes retournent `HTTP/1.1 200 OK` avec `X-Served-By: web-b`. Après `docker compose start web-a`, les réponses alternent de nouveau entre `web-b` et `web-a`, sans avoir redémarré `gateway`.

![Arrêt de web-a](docs/captures/test-d-1-arret-web-a.jpg)
![Retour de web-a](docs/captures/test-d-2-retour-web-a.jpg)

**Ce que ça prouve :** grâce à la nouvelle tentative vers l'autre serveur (`proxy_next_upstream`), le portail reste disponible quand un serveur web s'arrête, et le serveur relancé est réintégré sans toucher à `gateway`.

### Test E – Panne de la base

```powershell
docker compose stop db
curl.exe -i http://localhost:8080/
curl.exe -i http://localhost:8080/sante
# Adminer : nouvelle connexion (échec attendu)
docker compose start db
# Adminer : nouvelle connexion (succès attendu)
```

**Résultat observé :**
- Pendant l'arrêt de `db` (`Container portail-campus-db-1 Stopped`), le portail répond `HTTP/1.1 200 OK` (servi par web-a) et `/sante` répond `200 OK` avec le texte `OK`.
- La connexion Adminer échoue avec le message `php_network_getaddresses: getaddrinfo failed: No address associated with hostname` : le nom `db` n'existe plus.
- Après le redémarrage de `db`, la connexion Adminer fonctionne de nouveau (utilisateur `campus_user`, base `campus`, table `verification` visible).

![Arrêt de db et portail](docs/captures/test-e-1-arret-db.jpg)
![Santé pendant la panne](docs/captures/test-e-2-sante.jpg)
![Échec de connexion Adminer](docs/captures/test-e-3-adminer-echec.jpg)
![Connexion rétablie](docs/captures/test-e-4-adminer-ok.jpg)

**Ce que ça prouve :** le portail et le proxy ne dépendent pas de la base. Seule l'interface d'administration est touchée par la panne de `db`, et tout revient à la normale après son redémarrage.

### Test F – Persistance

Dans Adminer (base `campus`, onglet Requête SQL) :

```sql
CREATE TABLE verification (message VARCHAR(80));
INSERT INTO verification VALUES ('Groupe 08');
```

```powershell
docker compose down
docker compose up -d
```

**Résultat observé :** la table `verification` est créée et la ligne `Groupe 08` est insérée. Après `docker compose down` puis `docker compose up -d`, on se reconnecte à Adminer : la table `verification` existe toujours et `SELECT * FROM verification` renvoie la ligne **« Groupe 08 »** (1 ligne).

![Création de la table et insertion](docs/captures/test-f-1-creation.jpg)
![Donnée de test (1 ligne)](docs/captures/test-f-2-donnee.jpg)
![Après recréation des conteneurs](docs/captures/test-f-3-apres-recreation.jpg)
![Donnée retrouvée](docs/captures/test-f-4-donnee-retrouvee.jpg)

**Ce que ça prouve :** les données sont stockées dans le volume nommé `db_data`, qui survit à la suppression des conteneurs.

**Effet de l'option `-v` :** `docker compose down -v` supprime aussi les volumes nommés déclarés dans le fichier Compose. Le volume `db_data` serait effacé : la base `campus` repartirait vide et la ligne de test serait perdue. Nous n'avons donc pas utilisé `-v` pour ce test.

## 4. Limites et améliorations

**Si `gateway` s'arrête :** plus aucune adresse n'est accessible (portail, Adminer, `/sante`), car c'est le seul point d'entrée. `restart: unless-stopped` le relance automatiquement si le conteneur plante.

**Si le poste hôte s'arrête :** tous les services s'arrêtent, car tout tourne sur la même machine.

**Modification proposée :** placer deux conteneurs `gateway` derrière une adresse IP virtuelle (par exemple avec Keepalived) pour supprimer le point d'entrée unique. Pour réduire le risque lié au poste hôte, il faudrait répartir les services sur plusieurs machines (par exemple avec Docker Swarm ou Kubernetes).

**Limite connue :** Nginx résout les noms `web-a` et `web-b` au démarrage de `gateway`. Si un conteneur recevait une nouvelle adresse IP après un redémarrage, il faudrait recharger la configuration avec `docker compose exec gateway nginx -s reload`.

## 5. Problème rencontré

**Problème :** l'installation de Docker Desktop sous Windows a échoué avec le message « Virtual Machine Platform is not enabled ». Docker Desktop ne démarrait pas (état « Engine stopped »).

**Ce qui nous a aidés :** le message d'erreur lui-même indiquait la fonction Windows manquante. Nous avons ouvert PowerShell en administrateur, lancé `Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform`, puis redémarré Windows. Docker Desktop a ensuite démarré, et `docker compose version` puis `docker compose ps` ont confirmé que tout fonctionnait.

## 6. Structure du dépôt

```
compose.yaml
portail/        Dockerfile, index.html, default.conf
proxy/          default.conf
docs/           architecture.png et captures/ (preuves des tests A à F)
.env.example    .gitignore    README.md
```

Le fichier `.env` (mots de passe) est exclu du dépôt par `.gitignore`.
