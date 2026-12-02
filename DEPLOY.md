# Déploiement d'une instance

Ce document décrit comment déployer l'application sur un serveur en ligne (cible `prod`).
Pour le développement local, voir le `README.md` (`make start`, https://localhost:8543).

**Portée importante** : une instance = **un seul foyer**. Tous les membres connectés voient
l'ensemble des données du foyer (comptes, opérations, budgets). Ne pas ouvrir l'instance à des
personnes de confiance différentes sans filtrage réseau (voir « Sécurité réseau »).

## 1. Prérequis serveur

- Docker + Docker Compose v2 (rien d'autre à installer sur le serveur : PHP 8.5, `pdftotext`
  et Python 3 sont embarqués dans l'image).
- Ports ouverts sur le pare-feu : **80 TCP, 443 TCP, 443 UDP** (HTTP/3).
- Un nom de domaine avec un enregistrement DNS A/AAAA pointant sur le serveur (nécessaire pour
  le certificat HTTPS Let's Encrypt automatique de Caddy).
- Ressources : aucune limite imposée par les fichiers Compose ; prévoir de la place disque pour
  les volumes `database_data`, `caddy_data`, `caddy_config` et le dossier `data/` (relevés, backups).

## 2. Préparation

Cloner le dépôt sur le serveur, puis créer un fichier `.env.local` (non versionné) à la racine :

```bash
APP_SECRET=$(openssl rand -hex 32)
POSTGRES_PASSWORD=$(openssl rand -hex 32)
CADDY_MERCURE_JWT_SECRET=$(openssl rand -hex 32)
# Pepper HMAC des numéros de compte : ne JAMAIS changer après le premier import
ACCOUNT_NUMBER_PEPPER=$(openssl rand -hex 32)
# Licence PrimeVue Community (gratuite) : https://primeui.dev/licenses/community
VITE_PRIMEUI_LICENSE=<ta-cle>
```

Variables optionnelles :

| Variable | Rôle |
|---|---|
| `VEHICLE_LOOKUP_PROVIDER=rapidapi` + `VEHICLE_LOOKUP_TOKEN` | Pré-remplissage fiche véhicule par plaque (désactivé par défaut) |
| `SERVER_NAME=banque.example.fr` | Nom de domaine public (HTTPS Let's Encrypt auto) |
| `SERVER_NAME=banque.example.fr` | Nom de domaine public (HTTPS Let's Encrypt auto) |
| `CADDY_SITE_ADDRESS=http://192.0.2.10` | **Accès LAN sans domaine, recommandé pour des smartphones** : sert en HTTP clair (le préfixe `http://` désactive TLS). Prévoir aussi `DEFAULT_URI=http://192.0.2.10` et `CADDY_MERCURE_PUBLIC_URL=http://192.0.2.10/.well-known/mercure` (sinon mixed content bloqué). Accès direct `http://192.0.2.10/` depuis n'importe quel appareil, rien à configurer. **HTTP = trafic non chiffré sur le LAN** : n'accepter que sur un réseau de confiance (voir « Sécurité réseau »). |
| `CADDY_TLS="tls internal"` | Variante HTTPS pour nom local (`SERVER_NAME=banque.lan` + entrée `/etc/hosts` côté clients) : certificat auto-signé CA interne Caddy. Nécessaire si `SERVER_NAME` est une IP en HTTPS, car curl/les navigateurs n'envoient pas de SNI pour une IP littérale → handshake refusé (`curl` code 000). |
| `HTTP_PORT=80` / `HTTPS_PORT=443` | Ports publiés sur l'hôte (défaut 8180/8543) |
| `BIND_ADDRESS=0.0.0.0` | Exposer au-delà de localhost (défaut `127.0.0.1`) |

En cible `prod`, `APP_SECRET`, `POSTGRES_PASSWORD`, `CADDY_MERCURE_JWT_SECRET` et
`ACCOUNT_NUMBER_PEPPER` sont **obligatoires** : le démarrage échoue sinon (`compose.prod.yaml`).
La valeur par défaut versionnée de `ACCOUNT_NUMBER_PEPPER` est refusée au démarrage.

L'image prod **n'embarque pas `.env.local`** (exclu par `.dockerignore`) et fige `.env` au build
(`composer dump-env prod`) : une variable lue par Symfony n'atteint le conteneur que si
`compose.prod.yaml` la relaie dans `environment:`. Toute nouvelle variable de `.env.local`
utile en prod doit y être ajoutée.

**Piège : Docker Compose ne lit pas `.env.local`.** Compose n'interpole les `${VAR}` que
depuis le fichier `.env` du projet (et le shell) ; `.env.local` n'est lu que par Symfony,
au runtime. Sans précaution, le démarrage échoue avec
`required variable CADDY_MERCURE_JWT_SECRET is missing a value`. Deux solutions :
préfixer **toutes** les commandes Compose de `--env-file .env --env-file .env.local`
(plusieurs `--env-file` sont acceptés, le dernier est prioritaire), ou recopier les secrets
dans `.env` (fichier versionné : ne pas committer le résultat). Dans toute la suite de ce
document, `DCP` désigne :

```bash
DCP="docker compose --env-file .env --env-file .env.local -f compose.yaml -f compose.prod.yaml"
# si vous montez data/ via compose.prod.local.yaml, ajoutez aussi : -f compose.prod.local.yaml
```

Autre piège : `compose.prod.yaml` est **indispensable** dans toute commande Compose en prod
(c'est lui qui définit l'image `app-php-prod` et le `build` du service `php`) ; sans lui,
Compose échoue avec `service "php" has neither an image nor a build context specified`.

## 3. Build et démarrage (prod)

```bash
$DCP build --pull
$DCP up --detach --wait
```

- L'image `app-php-prod` embarque le front buildé (Vite) et tourne en `APP_ENV=prod`
  (opcache preload, HSTS + CSP injectés par Caddy, utilisateur non-root `www-data` UID 33).
- Le conteneur `php` attend la base, puis joue automatiquement les migrations Doctrine
  (`frankenphp/docker-entrypoint.sh`).
- `database` (Postgres 17) n'est **pas** exposé sur l'hôte en prod.
- HTTPS : si `SERVER_NAME` est un domaine public joignable, Caddy obtient automatiquement un
  certificat Let's Encrypt. Sans domaine public (IP, réseau local) : soit `CADDY_SITE_ADDRESS=http://<IP>`
  pour servir en HTTP clair (pratique pour des smartphones, voir tableau ci-dessus), soit un nom
  local + `CADDY_TLS="tls internal"` (certificat auto-signé à valider dans le navigateur).

Application disponible sur `https://<SERVER_NAME>` (ou `https://<SERVER_NAME>:<HTTPS_PORT>`).

## 4. Initialisation

```bash
# Foyer + catégories par défaut (idempotent)
$DCP exec php bin/console app:setup

# Un compte de connexion par personne du foyer (pas d'inscription en ligne)
$DCP exec php bin/console app:member:add <identifiant> "<Nom affiché>"
```

## 5. Données et sauvegardes

- `data/` (relevés PDF/CSV, `inbox/`, `comptes.ini`, `backups/`) est exclu des images
  (`.dockerignore`). En dev il est monté via `./:/app` ; **en prod, montez-le explicitement**,
  par exemple via un fichier `compose.prod.local.yaml` :

  ```yaml
  services:
    php:
      volumes:
        - ./data:/app/data
  ```

  puis ajoutez `-f compose.prod.local.yaml` à `DCP` (toutes les commandes Compose).
- **Droits sur `data/`** : en prod le conteneur `php` tourne en `www-data` (UID 33). Si `data/`
  a été copié sur l'hôte avec un autre propriétaire (ex. `scp` en root), le backup automatique
  échoue (`Permission denied` sur `data/backups/*.tmp`) et les imports sont impossibles.
  Corriger sur l'hôte :

  ```bash
  sudo chown -R 33:33 data
  ```

- Rangement des relevés côté serveur (l'image embarque `python3`, `pdftotext` et `tools/`) :

  ```bash
  $DCP exec php python3 -I tools/ranger_releves.py            # simulation
  $DCP exec php python3 -I tools/ranger_releves.py --apply    # réel
  ```

- Sauvegarde de la base : `make backup` en local ; en prod, `$DCP exec php bin/console app:backup`
  (dump gzipé dans `data/backups/banque-<date>.sql.gz`).

### Restaurer un dump

**Ne jamais restaurer sur une base dont le schéma existe déjà** (migrations jouées au
démarrage du conteneur `php`) : le dump tente de recréer tables, index et contraintes →
`relation "..." already exists` en cascade et données partiellement insérées. Toujours
repartir d'un schéma vide :

```bash
# base encore en ligne (migrations déjà jouées) : vider le schéma
$DCP exec -T database psql -U banque -d banque -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"

# ou base neuve : supprimer le volume (conteneurs arrêtés)
$DCP down
docker volume rm banque_database_data
$DCP up --detach --wait database

# puis, dans les deux cas :
zcat data/backups/banque-<date>.sql.gz | $DCP exec -T database psql -U banque banque
```

### Migrer les données d'une instance locale vers le serveur

1. Sur le poste local : `make backup` → `data/backups/banque-<date>.sql.gz`.
2. Copier vers le serveur : `scp -r data/ user@serveur:~/banque/data/` et
   `scp .env.local user@serveur:~/banque/.env.local`.
3. Sur le serveur : `sudo chown -R 33:33 data` (voir droits ci-dessus), puis restaurer le dump
   (procédure ci-dessus), puis `$DCP exec php bin/console app:setup` et
   `app:member:add` pour recréer les accès.
4. **`ACCOUNT_NUMBER_PEPPER` doit être identique** à celui de l'instance locale (copié via
   `.env.local`) : ne jamais le régénérer, sinon les empreintes des numéros de compte
   deviennent illisibles.

### Sauvegardes automatiques

Le conteneur `php` peut tourner les backups tout seul (dump + rotation, voir ADR 0019). Dans
`.env.local` :

```bash
BACKUP_ENABLED=true      # lance app:backup --watch en arrière-plan au démarrage du conteneur
BACKUP_INTERVAL=1d       # fréquence : secondes, ou suffixe m/h/d/w (30m, 12h, 1d, 1w…)
BACKUP_KEEP=14           # nombre de dumps conservés, les plus anciens sont supprimés
```

Puis recréer le conteneur : `$DCP up -d php`.
Logs du watcher : `$DCP logs php` (ligne « Backup base effectué » / « app:backup --watch démarré »).

### Sauvegardes externes (Google Drive)

Un service Compose dédié copie `data/backups/` vers un stockage externe avec **rclone**
(profil Docker `backup-remote`). Configuration dans `.env.local` :

```bash
COMPOSE_PROFILES=backup-remote          # démarre le service rclone
BACKUP_REMOTE=gdrive:treso-foyer/backups # destination rclone (dossier créé au besoin)
BACKUP_REMOTE_INTERVAL=1d               # fréquence de synchronisation
# Identifiants du remote Google Drive (rclone lit RCLONE_CONFIG_<REMOTE>_* en env) :
RCLONE_CONFIG_GDRIVE_TYPE=drive
RCLONE_CONFIG_GDRIVE_SCOPE=drive
RCLONE_CONFIG_GDRIVE_TOKEN={"access_token":"...","token_type":"Bearer","refresh_token":"...","expiry":"..."}
```

Obtenir le token une fois sur un poste avec navigateur :

```bash
docker run -it --rm rclone/rclone authorize "drive"
# colle le JSON affiché dans RCLONE_CONFIG_GDRIVE_TOKEN (une seule ligne, dans .env.local)
```

Le service monte `data/backups/` en **lecture seule** et ne démarre vraiment l'upload que si
`BACKUP_REMOTE` est renseigné. Démarrage : `$DCP up -d`.
Logs : `$DCP logs backup-remote`. Autre remote (S3, Dropbox…) : même mécanisme,
avec `RCLONE_CONFIG_<REMOTE>_TYPE` adapté et `BACKUP_REMOTE=<remote>:<chemin>`.

## 5b. Certificat Let's Encrypt par DNS-01 (OVH) quand 80/443 publics sont pris

Si la box occupe déjà 80/443 (ex. interface d'admin de la box), Let's Encrypt en HTTP-01 est
impossible. On passe alors le certificat en **challenge DNS-01 via l'API OVH** (aucun port
entrant requis) avec `certbot/dns-ovh`, et Caddy sert ce certificat via `CADDY_TLS`.
Le port public HTTPS est alors un port alternatif (ex. 8443) forwardé par la box.

1. **Token API OVH** : <https://www.ovh.com/auth/api/createToken/> — droits `GET,PUT,POST,DELETE`
   sur `/domain/zone/*`. Noter Application Key, Application Secret, Consumer Key.
2. **DNS OVH** : record `banque.example.com` type A → IP publique de la box.
3. **Box** : forward `8443/tcp` → `192.0.2.10:443`.
4. Sur le serveur, credentials et premier certificat :

   ```bash
   mkdir -p ~/banque/data/certs
   cat > ~/banque/data/certs/ovh.ini <<'EOF'
   dns_ovh_application_key = <AK>
   dns_ovh_application_secret = <AS>
   dns_ovh_consumer_key = <CK>
   EOF
   chmod 600 ~/banque/data/certs/ovh.ini

   sudo docker run --rm -v ~/banque/data/certs:/etc/letsencrypt \
     -v ~/banque/data/certs/ovh.ini:/creds/ovh.ini:ro \
     certbot/dns-ovh:latest certonly --dns-ovh --dns-ovh-credentials /creds/ovh.ini \
     -d banque.example.com --cert-name banque.example.com -m <email> --agree-tos --non-interactive
   ```

5. `.env.local` :

   ```bash
   SERVER_NAME=banque.example.com
   HTTPS_PORT=8443
   HTTP_PORT=8180
   BIND_ADDRESS=0.0.0.0
   DEFAULT_URI=https://banque.example.com:8443
   CADDY_MERCURE_PUBLIC_URL=https://banque.example.com:8443/.well-known/mercure
   CADDY_TLS=tls /app/data/certs/live/banque.example.com/fullchain.pem /app/data/certs/live/banque.example.com/privkey.pem
   ```

   (`data/` est déjà monté dans le conteneur via `compose.prod.local.yaml`.)
6. `sudo chown -R 33:33 ~/banque/data/certs` (le conteneur lit en UID 33) puis
   `$DCP up -d --force-recreate php`.
7. **Renouvellement** (cert LE = 90 jours), cron hôte :

   ```
   0 3 * * * cd /home/<user>/banque && sudo docker run --rm -v $PWD/data/certs:/etc/letsencrypt -v $PWD/data/certs/ovh.ini:/creds/ovh.ini:ro certbot/dns-ovh:latest renew --cert-name banque.example.com --non-interactive && sudo chown -R 33:33 data/certs && docker compose --env-file .env --env-file .env.local -f compose.yaml -f compose.prod.yaml -f compose.prod.local.yaml restart php
   ```

Accès : `https://banque.example.com:8443/` — certificat valide, aucune config côté clients.

## 6. Sécurité réseau

- L'API exige une session authentifiée (`^/api` → `ROLE_USER`, `config/packages/security.yaml`) ;
  login par cookie de session avec limitation à 5 tentatives/minute. Les pages hors `/api` servent
  la coquille SPA publique (le front redirige vers la page de connexion).
- En prod, HSTS et une CSP stricte sont actifs (`compose.prod.yaml`).
- Recommandations réseau : restreindre l'accès à des IP de confiance (pare-feu / VPN) ou ajouter
  un `fail2ban` sur les 401 de `/api/login`, car 1 instance = 1 foyer et tous les membres voient tout.
- Ne jamais committer `.env.local` ni de secrets ; ne jamais exposer le port Postgres.

## 7. Commandes utiles

```bash
# Logs
$DCP logs --tail=100 --follow php

# Console Symfony
$DCP exec php bin/console <commande>

# État des conteneurs
$DCP ps
```

## 8. Limites connues

- Mono-foyer : pas de création de foyer ni d'inscription depuis l'interface web (CLI uniquement).
- L'ADR 0001 indique un usage visé « local » ; la cible `prod` existe (image dédiée) mais le
  multi-foyer nécessiterait de filtrer toutes les requêtes par le foyer du membre connecté
  (aujourd'hui : foyer unique global via `App\Api\HouseholdProvider`).

## 9. Mise à jour d'une instance déployée

Procédure complète, à exécuter depuis la racine du dépôt sur le serveur (avec `DCP` défini
comme en section 2 ; ajoutez `-f compose.prod.local.yaml` si vous montez `data/`) :

```bash
# 0. Sauvegarde de précaution (avant toute mise à jour)
$DCP exec php bin/console app:backup   # dump dans data/backups/banque-<date>.sql.gz

# 1. Récupérer la nouvelle version
git pull

# 2. Reconstruire l'image et redémarrer
$DCP build --pull
$DCP up --detach --wait
#    -> les migrations Doctrine sont jouées automatiquement au démarrage
#       (frankenphp/docker-entrypoint.sh), --wait attend que le conteneur soit sain

# 3. Vérifier
$DCP ps                 # php + database healthy
curl -s https://<SERVER_NAME>/api/health                               # endpoint public
$DCP logs --tail=50 php
# puis se connecter sur l'interface pour contrôler visuellement
```

**En cas de problème** (rollback) :

```bash
# revenir au commit précédent et reconstruire
$DCP down
git checkout <commit-précédent>
$DCP build --pull
$DCP up --detach --wait

# si la base a été migrée et doit être restaurée : schéma vide d'abord (voir section 5)
$DCP down
docker volume rm banque_database_data
$DCP up --detach --wait database
zcat data/backups/banque-<date>.sql.gz | $DCP exec -T database psql -U banque banque
```

Règles :
- toujours `make backup` **avant** `git pull` + rebuild, jamais après ;
- ne jamais changer `ACCOUNT_NUMBER_PEPPER` (les empreintes des numéros de compte deviendraient illisibles) ;
- les migrations sont idempotentes et jouées automatiquement ; en cas de migration destructive,
  restaurer le dump sur une base vierge plutôt que de tenter un retour arrière de schéma.
