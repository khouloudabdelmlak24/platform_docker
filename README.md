# Plateforme Santé Digitale : évaluation du risque cardiovasculaire

Projet de fin d'études (PFE). Application web où un **médecin** évalue le risque cardiovasculaire de ses **patients** à l'aide d'un modèle de machine learning (XGBoost) dont les résultats sont **expliqués** (SHAP). Le patient consulte ses propres données ; l'**administrateur** consulte le journal d'audit.

> **Outil d'aide à la décision.** Les résultats ne constituent ni un diagnostic ni un avis médical (voir « Limites »).

## Architecture

| Service | Technologie | Port | Dépôt GitHub |
|---|---|---|---|
| Frontend | Angular (nginx en Docker) | 4200 | `platform_frontend` |
| Backend | Spring Boot 4 / Java 21, JWT | 8082 | `platform` |
| Service IA | FastAPI, XGBoost, SHAP (Python 3.12) | 8001 (local uniquement) | `platform_ia` |
| Base de données | MySQL 8 | 3306 (local uniquement) | (ce dépôt : `platform_docker`) |

Dépôts : `https://github.com/khouloudabdelmlak24/<nom du dépôt>`

Flux d'une prédiction : navigateur → backend (JWT, rôle médecin) → service IA (clé API) → modèle XGBoost + SHAP → résultat enregistré en base → affichage (score, niveau, facteurs).

Les ports de MySQL et du service IA sont publiés sur `127.0.0.1` : ils ne sont joignables que depuis l'ordinateur qui héberge Docker.

## Organisation des dossiers attendue

Le fichier `docker-compose.yml` construit les images à partir de ces chemins relatifs :

```
C:\Users\khoul\
├── Downloads\               <- ce dépôt (docker-compose.yml, .env.example)
│   ├── platform\            <- dépôt "platform" (backend)
│   └── frontend\            <- dépôt "platform_frontend"
└── ia_service\              <- dépôt "platform_ia"
```

## Lancer le projet avec Docker

Prérequis : **Docker Desktop** démarré (« Engine running »).

Le port 3306 doit être libre : arrêter MySQL dans XAMPP (et le service MySQL Windows) avant de lancer.

### 1. Créer le fichier `.env` (secrets)

Les secrets ne sont **jamais** dans le code ni sur GitHub. Ils sont lus depuis un fichier `.env`, placé à côté de `docker-compose.yml` et ignoré par Git. Sans lui, `docker compose` s'arrête avec un message qui nomme la variable manquante.

| Variable | Rôle |
|---|---|
| `DB_PASSWORD` | Mot de passe du compte `root` de MySQL |
| `JWT_SECRET` | Clé qui signe les jetons d'accès (96 caractères hexadécimaux recommandés) |
| `IA_API_KEY` | Clé que le backend envoie au service IA (en-tête `X-API-Key`) |
| `JWT_EXPIRATION` | Durée de vie du jeton d'accès en millisecondes (900000 = 15 minutes) |

Le fichier `.env.example` montre le format. Pour générer un `.env` avec des secrets aléatoires :

```powershell
cd C:\Users\khoul\Downloads
function New-Secret($bytes) {
    $b = New-Object byte[] $bytes
    [System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b)
    ($b | ForEach-Object { $_.ToString("x2") }) -join ""
}
if (-not (Test-Path .env)) {
    $envContent = @"
DB_PASSWORD=$(New-Secret 24)
JWT_SECRET=$(New-Secret 48)
IA_API_KEY=$(New-Secret 24)
JWT_EXPIRATION=900000
"@
    $envContent = $envContent -replace "`r`n", "`n"
    [System.IO.File]::WriteAllText("$PWD\.env", $envContent)
}
```

Conserver une copie du `.env` dans un endroit sûr : Git ne le sauvegarde pas.

> Sur une base MySQL **déjà initialisée**, changer `DB_PASSWORD` dans `.env` ne change pas le mot de passe réel : il faut aussi exécuter `ALTER USER 'root'@'%' IDENTIFIED BY '...'` (et pour `'root'@'localhost'`) dans le conteneur. Le mot de passe n'est pris en compte à la création qu'à la toute première initialisation.

### 2. Démarrer

```powershell
cd C:\Users\khoul\Downloads
docker compose up --build -d
docker compose ps
```

Le premier build prend plusieurs minutes. Le backend met 30 à 40 secondes à démarrer après les autres services.

| Accès | URL |
|---|---|
| Application | http://localhost:4200 |
| API backend | http://localhost:8082 |
| Service IA (santé) | http://localhost:8001/health |
| Service IA (documentation) | http://localhost:8001/docs |

Les routes du service IA autres que `/health` et la documentation exigent l'en-tête `X-API-Key` (valeur de `IA_API_KEY`).

### Premier démarrage : la base est vide

La base MySQL de Docker est neuve : aucun compte n'existe. Pour reprendre une base existante (par exemple celle de XAMPP) :

```powershell
# 1. Exporter depuis la base source (MySQL source démarré, Docker mysql arrêté)
C:\xampp\mysql\bin\mysqldump.exe -u root --default-character-set=utf8mb4 --result-file=sante_dump.sql sante_digitale_v2
```

```
:: 2. Importer dans Docker (Invite de commandes cmd, pas PowerShell)
:: Remplacer MOT_DE_PASSE par la valeur de DB_PASSWORD du fichier .env (aucun espace après -p)
docker exec -i sante_mysql mysql -uroot -pMOT_DE_PASSE --default-character-set=utf8mb4 sante_digitale_v2 < sante_dump.sql
```

Supprimer ensuite `sante_dump.sql` : il contient des données de la base.

Les tables ajoutées par les évolutions (par exemple `alerts`, `refresh_tokens`) sont créées automatiquement par le backend au démarrage.

### Comptes de test (développement uniquement)

| Rôle | Email | Mot de passe |
|---|---|---|
| Médecin | medecin@sante.tn | doctor1234 |
| Patient | patient@sante.tn | patient1234 |
| Administrateur | admin@sante.tn | admin1234 |

Ces comptes sont destinés aux tests : ne jamais les réutiliser en production.

### Commandes utiles

```powershell
docker compose logs backend --tail 50    # logs du backend
docker compose stop                      # arrêter sans rien perdre
docker compose down                      # supprimer les conteneurs (la base est conservée)
docker compose down -v                   # tout supprimer, y compris la base
```

### Lancer le backend depuis IntelliJ

Le backend exige la variable `JWT_SECRET`. Dans IntelliJ : **Run**, **Edit Configurations**, champ **Environment variables** : `JWT_SECRET=<valeur du .env>`, et `DB_PASSWORD=<valeur du .env>` si le backend se connecte au MySQL de Docker.

## Problèmes connus et solutions

| Symptôme | Cause | Solution |
|---|---|---|
| `ports are not available ... 3306` | MySQL de XAMPP ou service MySQL Windows déjà lancé | Arrêter MySQL dans XAMPP (et le service Windows si besoin) puis `docker compose up -d` |
| `docker compose` : « variable manquante, voir .env.example » | Le fichier `.env` n'existe pas ou une variable y manque | Créer le `.env` (voir plus haut) |
| Login : « Email ou mot de passe incorrect » | Base Docker vide | Importer une base (voir ci-dessus) |
| Login : 423 « Compte temporairement verrouillé » | 5 échecs de connexion consécutifs | Attendre 15 minutes (le déverrouillage est automatique) |
| Prédiction : 503 « service IA indisponible » | Le backend n'atteint pas le service IA | Vérifier `IA_SERVICE_URL=http://ia-service:8001`, que `IA_API_KEY` est identique des deux côtés, et `docker compose logs backend` |
| `unsupported URI http://ia_service:8001` | Java refuse le caractère `_` dans un nom d'hôte | Le compose donne au service IA l'alias réseau `ia-service` (sans `_`) |
| Connexion refusée juste après `up` | Le backend démarre encore | Attendre 30 à 40 s |
| 401 sur une route API | Jeton d'accès absent ou expiré (15 min) | L'interface le renouvelle automatiquement avec le jeton de renouvellement ; en test manuel, se reconnecter ou appeler `/api/auth/refresh` |
| 403 sur une route API | Le rôle de l'utilisateur n'a pas le droit, ou règle manquante dans `SecurityConfig` | Vérifier le rôle et la règle de la route |
| Le backend ne démarre pas : `Could not resolve placeholder 'JWT_SECRET'` | Variable absente (lancement hors Docker) | Définir `JWT_SECRET` (voir « Lancer le backend depuis IntelliJ ») |
| `Access denied for user 'root'` côté backend | `DB_PASSWORD` du `.env` différent du mot de passe réel de MySQL | Aligner les deux avec `ALTER USER` (voir plus haut) |
| `Data truncated for column 'type'` à l'enregistrement d'une alerte | Colonne `enum` MySQL créée avant l'ajout d'un nouveau type d'alerte (`ddl-auto=update` ne modifie pas un enum existant) | Supprimer la table `alerts` (si elle est vide) : `docker compose exec mysql mysql -uroot -p<DB_PASSWORD> -e "DROP TABLE sante_digitale_v2.alerts;"` puis relancer le backend |
| L'ancienne interface s'affiche sur le port 4200 | Le conteneur nginx sert encore l'ancienne version | `docker compose up -d --build frontend`, ou `docker compose stop frontend` avant d'utiliser `ng serve` |
| Les en-têtes de sécurité Nginx sont absents après modification de `nginx.conf` | L'image n'a pas été reconstruite | `docker compose build --no-cache frontend` puis `docker compose up -d frontend` |

## Tests

Service IA (depuis `ia_service`, environnement virtuel activé) :

```powershell
python -m pip install pytest httpx
python -m pytest tests -v
```

10 tests : santé, bornes du score, cohérence des niveaux, validation des entrées, explications SHAP, informations du modèle.

Backend (depuis `platform`) :

```powershell
.\mvnw.cmd test "-Dtest=*Test"
```

35 tests unitaires (Mockito, sans base de données) :

| Classe | Tests | Objet |
|---|---|---|
| `AlertRuleServiceTest` | 12 | Règles d'alerte (tension, glycémie, cholestérol, IMC, variations brusques) |
| `RecommendationEngineTest` | 7 | Priorité des conseils, mode de vie, IMC |
| `AuditLogQueryServiceTest` | 5 | Filtres et pagination du journal d'audit, absence de fuite de l'utilisateur |
| `AuthServiceLoginTest` | 6 | Compteur d'échecs, verrouillage 15 minutes, remise à zéro |
| `RefreshTokenServiceTest` | 5 | Empreinte stockée, rotation, jeton expiré, réutilisation |

Le motif `*Test` exclut volontairement `PlatformApplicationTests`, qui exige une vraie base MySQL.

### Intégration continue

Chaque `git push` déclenche GitHub Actions (onglet **Actions** de chaque dépôt) :

- `platform` : Java 21, tests unitaires, puis compilation du JAR.
- `platform_frontend` : Node 22, `npm ci`, puis compilation Angular.

## Sprint 4 : mesures, mode de vie, alertes et recommandations

### Endpoints

| Méthode | URL | Rôles | Description |
|---|---|---|---|
| GET | `/api/patients/{id}/measurements?from=&to=` | Patient (le sien), Médecin | Mesures, filtre par dates (yyyy-MM-dd) |
| PUT / DELETE | `/api/patients/{id}/measurements/{mid}` | Patient (le sien), Médecin | Modifier ou supprimer une mesure |
| GET | `/api/patients/{id}/measurements/stats` | Patient (le sien), Médecin | Moyennes, min, max et tendances |
| GET / PUT | `/api/patients/{id}/lifestyle` | Patient (le sien), Médecin | Mode de vie |
| GET | `/api/patients/{id}/alerts?acknowledged=` | Patient (le sien), Médecin | Alertes d'un patient |
| GET | `/api/doctor/alerts?acknowledged=` | Médecin | Centre d'alertes |
| GET | `/api/doctor/alerts/count` | Médecin | Nombre d'alertes non traitées |
| PATCH | `/api/doctor/alerts/{id}/acknowledge` | Médecin | Acquitter une alerte |
| GET / POST | `/api/patients/{id}/recommendations` | Patient (le sien), Médecin | Lire ou recalculer les conseils |

### Règles d'alerte (seuils indicatifs, à faire valider par un médecin)

- Tension : crise hypertensive si systolique ≥ 180 ou diastolique ≥ 120 (critique) ; tension élevée si ≥ 140 ou ≥ 90 ; tension basse si < 90 ou < 60.
- Glycémie en g/L : élevée si ≥ 1.26 (critique à partir de 2.0) ; basse si < 0.70 (critique sous 0.54).
- Cholestérol en g/L : élevé si ≥ 2.4.
- IMC : obésité si ≥ 30 ; insuffisance pondérale si < 18.5.
- Variations : tension systolique ±30 mmHg ou poids ±3 kg par rapport à la mesure précédente.

### Validation des mesures

Tension systolique 50 à 300, diastolique 30 à 200 (la systolique doit être supérieure à la diastolique), glycémie 0.2 à 6 g/L, cholestérol 0.5 à 6 g/L, poids 20 à 300 kg, taille 100 à 250 cm.

### Interface

- Patient : niveau de risque, conseils et alertes, évolution (graphiques et tendances), mode de vie, saisie des mesures.
- Médecin : centre d'alertes avec acquittement, liste des patients et prédiction du risque.

## Sprint 5 : rapport PDF, audit, sécurité

### Nouveaux endpoints

| Méthode | URL | Rôles | Description |
|---|---|---|---|
| GET | `/api/patients/{id}/report` | Patient (le sien), Médecin | Rapport PDF : profil, risque et facteurs, mesures et statistiques, mode de vie, conseils, alertes |
| GET | `/api/admin/audit-logs?action=&email=&from=&to=&page=&size=` | Administrateur | Journal d'audit filtrable et paginé (taille maximale 100) |
| GET | `/api/admin/audit-logs/actions` | Administrateur | Liste des actions présentes dans le journal |
| GET | `/api/admin/stats` | Administrateur | Nombre d'utilisateurs, de médecins et de patients |
| POST | `/api/auth/refresh` | Public | Échange un jeton de renouvellement contre un nouveau couple de jetons |
| POST | `/api/auth/logout` | Public | Annule le jeton de renouvellement (déconnexion) |

La réponse de `/api/auth/login` et `/api/auth/register` contient maintenant `token` (jeton d'accès) et `refreshToken`.

Actions inscrites dans le journal d'audit : `LOGIN`, `LOGOUT`, `REGISTER`, `LOGIN_FAILED`, `LOGIN_BLOCKED`, `ACCOUNT_LOCKED`, `TOKEN_REUSE_DETECTED`, `ADD_MEASUREMENT`, `UPDATE_MEASUREMENT`, `DELETE_MEASUREMENT`, `UPDATE_LIFESTYLE`, `ACKNOWLEDGE_ALERT`, `PREDICTION_EXECUTED`, `EXPORT_REPORT`.

### Mesures de sécurité

- **Jeton d'accès de 15 minutes** et **jeton de renouvellement de 7 jours à usage unique** : chaque renouvellement émet un nouveau jeton et annule l'ancien. La réutilisation d'un ancien jeton (vol présumé) annule toutes les sessions de l'utilisateur et est inscrite dans l'audit. Seule l'empreinte SHA-256 du jeton est stockée en base.
- **Verrouillage de compte** : 5 échecs de connexion consécutifs verrouillent le compte 15 minutes (réponse 423 avec le temps restant). Un succès remet le compteur à zéro. Les tentatives sur un email inconnu sont journalisées sans révéler que le compte n'existe pas.
- **Réponses d'erreur** : 401 pour un jeton absent ou expiré, 403 pour un rôle insuffisant, 400 pour une validation (avec le détail des champs), 404 pour une ressource introuvable.
- **Journal d'audit sans fuite** : l'API ne renvoie que l'email, le nom et l'action, jamais l'entité utilisateur (qui contient le hash du mot de passe).
- **Clé API entre Spring et le service IA** : le service IA refuse (401) tout appel sans l'en-tête `X-API-Key` valide, sauf `/health` et la documentation.
- **En-têtes de sécurité** : Spring (`Content-Security-Policy`, `X-Frame-Options: DENY`, `Referrer-Policy`, `X-Content-Type-Options`) et Nginx (les mêmes, plus `Permissions-Policy`, version masquée).
- **Secrets hors du code** : mot de passe MySQL, clé JWT et clé API dans le fichier `.env` (ignoré par Git) ; `show-sql` désactivé ; ports de MySQL et du service IA limités à `127.0.0.1`.

## Modèle de machine learning

- Données : jeu public « Cardiovascular Disease dataset » (Kaggle), 68 677 lignes après nettoyage. Les fichiers de données ne sont **pas** versionnés.
- Modèle : XGBoost, 13 variables (âge, genre, taille, poids, IMC, tensions systolique et diastolique, pression pulsée, cholestérol, glycémie, tabac, alcool, activité physique).
- Performances sur le jeu de test : exactitude 0,733 ; précision 0,750 ; rappel 0,689 ; F1 0,719 ; AUC 0,800.
- Explicabilité : SHAP (les 5 facteurs les plus influents par prédiction, 10 via `/explain`).
- Niveaux de risque : **LOW** < 0,30 ; **MODERATE** < 0,60 ; **HIGH** sinon.

## Limites et usage prudent

- **Aide à la décision uniquement** : ni diagnostic, ni substitut à l'avis d'un médecin.
- **Seuils non validés médicalement** : 0,30 et 0,60 (niveaux de risque), ainsi que les seuils d'alerte et les conseils du moteur de recommandations, sont des choix de développement. Un profil modéré peut obtenir un niveau élevé.
- **Valeurs par défaut** : quand le mode de vie n'est pas renseigné, le service suppose non-fumeur, pas d'alcool, activité physique, glycémie normale. Cela influence le score.
- **Données d'entraînement** : jeu public, pas de validation sur une population tunisienne ; le modèle peut mal généraliser.
- **Cholestérol et glycémie** : valeurs en g/L converties en 3 catégories par seuils (2,0 et 2,4 ; 1,10 et 1,26), une approximation de l'échelle du jeu d'entraînement.
- **Conseils et évaluation** : les conseils sont recalculés à la demande ; ils peuvent s'appuyer sur une évaluation de risque plus ancienne que les dernières mesures tant que le médecin n'a pas relancé la prédiction.
- **Rapport PDF** : il reprend les dernières données enregistrées et le même avertissement d'aide à la décision ; il n'a pas de valeur médicale ou légale.
- **Sécurité, ce qui reste à faire** : pas encore de HTTPS (donc pas de HSTS) ; le compte MySQL utilisé est `root` (un compte dédié aux droits limités est prévu) ; la politique `Content-Security-Policy` de Nginx autorise `'unsafe-inline'` et l'adresse locale du backend, à resserrer avec l'adresse de production ; les jetons de renouvellement expirés ne sont pas purgés de la base ; le verrouillage protège un compte précis, il n'y a pas de limitation de débit par adresse IP ; les mots de passe des comptes de test figurent dans ce fichier public et seront retirés.
- **Migrations** : le schéma est géré par `ddl-auto=update` ; une gestion versionnée des migrations (Flyway) est prévue pour la production.

## Avancement

- Sprint 1 : socle technique. Terminé.
- Sprint 2 : authentification JWT, rôles, tableaux de bord, journal d'audit. Terminé.
- Sprint 3 : modèle XGBoost + SHAP, service IA, intégration, historique, tests, Docker. Terminé.
- Sprint 4 : mesures (modification, suppression, statistiques, tendances), mode de vie, alertes, recommandations, graphiques, tests. Terminé.
- Sprint 5 : rapport PDF, écran d'audit admin, verrouillage de compte, refresh token, en-têtes de sécurité, clé API du service IA, secrets externalisés, tests et intégration continue. Terminé.
- Sprint 6 : intégration finale, déploiement de production (HTTPS, migrations), recette, documentation, version v1.0. À faire.