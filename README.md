# Plateforme Santé Digitale : évaluation du risque cardiovasculaire

Projet de fin d'études (PFE). Application web où un **médecin** évalue le risque cardiovasculaire de ses **patients** à l'aide d'un modèle de machine learning (XGBoost) dont les résultats sont **expliqués** (SHAP). Le patient consulte ses propres données ; l'**administrateur** consulte le journal d'audit.

> **Outil d'aide à la décision.** Les résultats ne constituent ni un diagnostic ni un avis médical (voir « Limites »).

## Architecture

| Service | Technologie | Port | Dépôt GitHub |
|---|---|---|---|
| Frontend | Angular (nginx en Docker) | 4200 | `platform_frontend` |
| Backend | Spring Boot 4 / Java 21, JWT | 8082 | `platform` |
| Service IA | FastAPI, XGBoost, SHAP (Python 3.12) | 8001 | `platform_ia` |
| Base de données | MySQL 8 | 3306 | (ce dépôt : `platform_docker`) |

Dépôts : `https://github.com/khouloudabdelmlak24/<nom du dépôt>`

Flux d'une prédiction : navigateur → backend (JWT, rôle médecin) → service IA → modèle XGBoost + SHAP → résultat enregistré en base → affichage (score, niveau, facteurs).

## Organisation des dossiers attendue

Le fichier `docker-compose.yml` construit les images à partir de ces chemins relatifs :

```
C:\Users\khoul\
├── Downloads\               <- ce dépôt (docker-compose.yml)
│   ├── platform\            <- dépôt "platform" (backend)
│   └── frontend\            <- dépôt "platform_frontend"
└── ia_service\              <- dépôt "platform_ia"
```

## Lancer le projet avec Docker

Prérequis : **Docker Desktop** démarré (« Engine running »).

Le port 3306 doit être libre : arrêter MySQL dans XAMPP (et le service MySQL Windows) avant de lancer.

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

### Premier démarrage : la base est vide

La base MySQL de Docker est neuve : aucun compte n'existe. Pour reprendre une base existante (par exemple celle de XAMPP) :

```powershell
# 1. Exporter depuis la base source (MySQL source démarré, Docker mysql arrêté)
C:\xampp\mysql\bin\mysqldump.exe -u root --default-character-set=utf8mb4 --result-file=sante_dump.sql sante_digitale_v2
```

```
:: 2. Importer dans Docker (Invite de commandes cmd, pas PowerShell)
docker exec -i sante_mysql mysql -uroot --default-character-set=utf8mb4 sante_digitale_v2 < sante_dump.sql
```

Supprimer ensuite `sante_dump.sql` : il contient des données de la base.

Les tables ajoutées par les évolutions (par exemple `alerts`) sont créées automatiquement par le backend au démarrage.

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

## Problèmes connus et solutions

| Symptôme | Cause | Solution |
|---|---|---|
| `ports are not available ... 3306` | MySQL de XAMPP ou service MySQL Windows déjà lancé | Arrêter MySQL dans XAMPP (et le service Windows si besoin) puis `docker compose up -d` |
| Login : « Email ou mot de passe incorrect » | Base Docker vide | Importer une base (voir ci-dessus) |
| Prédiction : 503 « service IA indisponible » | Le backend n'atteint pas le service IA | Vérifier `IA_SERVICE_URL=http://ia-service:8001` et `docker compose logs backend` |
| `unsupported URI http://ia_service:8001` | Java refuse le caractère `_` dans un nom d'hôte | Le compose donne au service IA l'alias réseau `ia-service` (sans `_`) |
| Connexion refusée juste après `up` | Le backend démarre encore | Attendre 30 à 40 s |
| 403 sans message sur une route API | Token expiré (durée 1 h), ou route non autorisée pour ce rôle dans `SecurityConfig` | Se reconnecter pour obtenir un nouveau token ; sinon vérifier la règle de la route |
| `Data truncated for column 'type'` à l'enregistrement d'une alerte | Colonne `enum` MySQL créée avant l'ajout d'un nouveau type d'alerte (`ddl-auto=update` ne modifie pas un enum existant) | Supprimer la table `alerts` (si elle est vide) : `docker compose exec mysql mysql -uroot -e "DROP TABLE sante_digitale_v2.alerts;"` puis relancer le backend |

## Tests

Service IA (depuis `ia_service`, environnement virtuel activé) :

```powershell
python -m pip install pytest httpx
python -m pytest tests -v
```

10 tests : santé, bornes du score, cohérence des niveaux, validation des entrées, explications SHAP, informations du modèle.

Backend (depuis `platform`) :

```powershell
.\mvnw.cmd test "-Dtest=AlertRuleServiceTest,RecommendationEngineTest"
```

19 tests unitaires : 12 pour les règles d'alerte (tension, glycémie, cholestérol, IMC, variations brusques) et 7 pour le moteur de recommandations (priorité des conseils, mode de vie, IMC).

## Sprint 4 : mesures, mode de vie, alertes et recommandations

### Nouveaux endpoints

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
- **Sécurité** : projet de développement ; durcissement prévu (journalisation SQL à désactiver, gestion des secrets, HTTPS).

## Avancement

- Sprint 1 : socle technique. Terminé.
- Sprint 2 : authentification JWT, rôles, tableaux de bord, journal d'audit. Terminé.
- Sprint 3 : modèle XGBoost + SHAP, service IA, intégration, historique, tests, Docker. Terminé.
- Sprint 4 : mesures (modification, suppression, statistiques, tendances), mode de vie, alertes, recommandations, graphiques, tests. Terminé.
- Sprints 5 et 6 : export PDF, sécurité (refresh token, verrouillage, secrets, en-têtes), tests et intégration continue, déploiement. À faire.