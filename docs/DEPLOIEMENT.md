# Guide de déploiement

Ce guide explique comment installer, configurer, exploiter et mettre en production la Plateforme Santé Digitale. Les commandes sont écrites pour **PowerShell sous Windows** avec **Docker Desktop**.

## 1. Prérequis

- Docker Desktop démarré (« Engine running »).
- Les quatre dépôts clonés côte à côte (voir l'organisation des dossiers dans le README).
- Ports libres sur la machine : **4200** (redirection HTTP), **4443** (HTTPS), **3306** (MySQL, limité à `127.0.0.1`). Arrêter MySQL de XAMPP et le service MySQL Windows s'ils tournent.
- Environ 4 Go de RAM disponibles pour Docker (le build du backend et du modèle IA est gourmand la première fois).

## 2. Configuration des secrets (`.env`)

Le fichier `.env` se trouve à côté de `docker-compose.yml`. Il est **ignoré par Git** et ne doit jamais être publié.

```powershell
cd C:\Users\khoul\Downloads
Copy-Item .env.example .env
notepad .env
```

| Variable | Rôle | Remarque |
|---|---|---|
| `DB_PASSWORD` | mot de passe `root` de MySQL | utilisé seulement pour l'administration |
| `DB_APP_USER` | compte MySQL de l'application | par exemple `sante_app` |
| `DB_APP_PASSWORD` | mot de passe de ce compte | long et aléatoire |
| `JWT_SECRET` | clé de signature des jetons | au moins 32 caractères aléatoires |
| `IA_API_KEY` | clé partagée backend ↔ service IA | longue chaîne aléatoire |
| `JWT_EXPIRATION` | durée du jeton d'accès en ms | 900000 (15 min) par défaut |

Pour générer une valeur aléatoire :

```powershell
-join ((48..57)+(65..90)+(97..122) | Get-Random -Count 48 | ForEach-Object {[char]$_})
```

Docker Compose refuse de démarrer si une variable obligatoire est absente (message `... manquant, voir .env.example`).

**Conservez une copie sûre de `.env`** (gestionnaire de mots de passe, jamais dans Git ni par email).

## 3. Certificat HTTPS

En local, on utilise un certificat auto-signé généré avec Docker (aucun OpenSSL à installer) :

```powershell
cd C:\Users\khoul\Downloads
New-Item -ItemType Directory -Force certs | Out-Null
docker run --rm -v "${PWD}\certs:/certs" alpine/openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /certs/server.key -out /certs/server.crt -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

Le dossier `certs\` est monté en lecture seule dans Nginx. Il ne doit jamais être versionné (la clé privée y est).

## 4. Démarrage

```powershell
cd C:\Users\khoul\Downloads
docker compose up --build -d
docker compose ps
```

Attendu : `sante_mysql` et `sante_ia` en `healthy`, `sante_backend` et `sante_frontend` en `Up`. Le backend met 30 à 40 secondes à démarrer. Les migrations Flyway créent le schéma au premier lancement.

Vérifications :

```powershell
curl.exe -I http://localhost:4200          # 301 vers https://localhost:4443/
curl.exe -k -I https://localhost:4443      # 200, en-têtes de sécurité présents
```

## 5. Compte MySQL dédié à l'application

L'application ne se connecte **pas** en `root`. Le compte dédié a les droits sur la base `sante_digitale_v2` uniquement (les droits de structure servent à Flyway pour les migrations). Exemple, à exécuter une fois, avec les valeurs de votre `.env` :

```powershell
$pw = ((Get-Content .env | Where-Object { $_ -like 'DB_PASSWORD=*' }) -replace '^DB_PASSWORD=','').Trim()
@'
CREATE USER IF NOT EXISTS 'sante_app'@'%' IDENTIFIED BY 'MOT_DE_PASSE_DE_DB_APP_PASSWORD';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, DROP, INDEX, REFERENCES ON sante_digitale_v2.* TO 'sante_app'@'%';
FLUSH PRIVILEGES;
'@ | docker exec -i -e MYSQL_PWD=$pw sante_mysql mysql -uroot
```

Remplacez `sante_app` et le mot de passe par les valeurs `DB_APP_USER` et `DB_APP_PASSWORD`.

## 6. Créer les premiers comptes

Une base neuve ne contient aucun compte.

1. Créer les comptes par l'interface d'inscription ou par l'API `POST /api/auth/register` (rôle patient par défaut).
2. Promouvoir un compte en médecin ou administrateur directement en base :

```powershell
"UPDATE sante_digitale_v2.users SET role='ADMIN'  WHERE email='admin@exemple.tn';"  | docker exec -i -e MYSQL_PWD=$pw sante_mysql mysql -uroot
"UPDATE sante_digitale_v2.users SET role='DOCTOR' WHERE email='medecin@exemple.tn';" | docker exec -i -e MYSQL_PWD=$pw sante_mysql mysql -uroot
```

Les mots de passe sont stockés hachés (BCrypt) : il n'est pas possible de les lire en base.

## 7. Exploitation courante

```powershell
docker compose ps                         # état des services
docker compose logs backend --tail 50     # logs du backend
docker compose logs frontend --tail 50    # logs de Nginx
docker compose restart                    # redémarrer tous les services
docker compose stop                       # arrêter sans rien perdre
docker compose down                       # supprimer les conteneurs (la base est conservée)
docker compose down -v                    # TOUT supprimer, y compris la base (irréversible)
```

Mise à jour après un changement de code :

```powershell
git pull                                  # dans chaque dépôt concerné
docker compose up -d --build backend frontend
```

Si une modification de `nginx.conf` semble ignorée : `docker compose build --no-cache frontend` puis `docker compose up -d frontend`.

### Sauvegarde et restauration de la base

```powershell
docker exec -e MYSQL_PWD=$pw sante_mysql mysqldump -uroot --default-character-set=utf8mb4 --result-file=/tmp/sauvegarde.sql sante_digitale_v2
docker cp sante_mysql:/tmp/sauvegarde.sql .\sauvegarde.sql
docker exec sante_mysql rm /tmp/sauvegarde.sql
```

Restauration :

```powershell
docker cp .\sauvegarde.sql sante_mysql:/tmp/sauvegarde.sql
docker exec -e MYSQL_PWD=$pw sante_mysql sh -c "mysql -uroot --default-character-set=utf8mb4 sante_digitale_v2 < /tmp/sauvegarde.sql"
```

Une sauvegarde contient des données de santé : la chiffrer, la stocker hors du dépôt Git, et la supprimer quand elle n'est plus utile.

## 8. Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| `ports are not available ... 3306` | MySQL de XAMPP ou service Windows actif | Arrêter MySQL, puis `docker compose up -d` |
| `... manquant, voir .env.example` | Variable absente de `.env` | Compléter `.env` |
| Avertissement du navigateur sur le certificat | Certificat auto-signé | Normal en local : « Paramètres avancés » puis « Continuer » |
| Connexion : 403 « Invalid CORS request » | Origine absente de la liste CORS | Vérifier `APP_CORS_ALLOWED_ORIGINS` dans `docker-compose.yml` (inclure `https://localhost:4443`) |
| Connexion : 401 « Email ou mot de passe incorrect » | Mauvais identifiants, ou compte absent de cette base | Vérifier le compte en base ; voir section 6 |
| Connexion : 423 | Compte verrouillé (5 échecs en 15 min) | Attendre 15 minutes, ou remettre `failed_login_attempts=0, locked_until=NULL` |
| Réponses 429 | Limitation de débit par IP | Attendre environ une minute |
| Prédiction : 503 | Service IA injoignable | `docker compose logs backend` ; vérifier `IA_SERVICE_URL` et `IA_API_KEY` |
| Page ancienne après redéploiement | Cache navigateur | `Ctrl+F5` |
| `ng serve` ne démarre pas (port 4200 pris) | Le conteneur frontend occupe le port | `docker compose stop frontend` avant `ng serve --proxy-config proxy.conf.json` |

## 9. Mise en production (checklist)

Ce qui change entre le local et un vrai serveur :

1. **Nom de domaine** pointant vers le serveur, et **pare-feu** n'ouvrant que 80 et 443 (rien sur 3306, 8001, 8082).
2. **Certificat Let's Encrypt** à la place du certificat auto-signé (par exemple avec Certbot ou Caddy devant Nginx), renouvellement automatique.
3. **Ports** du service `frontend` : `80:80` et `443:443` ; dans `nginx.conf`, remplacer la redirection `https://$host:4443$request_uri` par `https://$host$request_uri`.
4. **HSTS** : passer `max-age=300` à `max-age=31536000` dans `nginx.conf` une fois HTTPS validé (attention : irréversible tant que la durée court).
5. **CORS** : `APP_CORS_ALLOWED_ORIGINS` doit contenir uniquement l'URL publique (par exemple `https://sante.exemple.tn`).
6. **Secrets neufs** : générer de nouvelles valeurs pour `JWT_SECRET`, `IA_API_KEY`, `DB_PASSWORD`, `DB_APP_PASSWORD`. Ne jamais réutiliser les valeurs de développement. Changer ou supprimer les comptes de test.
7. **Profil Spring** `prod` actif (`SPRING_PROFILES_ACTIVE: prod`) : déjà positionné dans `docker-compose.yml`.
8. **Sauvegardes** automatiques de la base et test de restauration.
9. **Mises à jour** régulières des images (`mysql:8.0`, bases Python et Java) et reconstruction.
10. **Données de santé** : vérifier les obligations légales applicables (consentement, hébergement, durée de conservation) avant toute utilisation réelle. Le projet est un prototype académique non validé médicalement.
