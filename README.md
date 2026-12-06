# Plateforme Santé Digitale : évaluation du risque cardiovasculaire

Projet de fin d'études (PFE). Application web où un **médecin** évalue le risque cardiovasculaire de ses **patients** à l'aide d'un modèle de machine learning (XGBoost) dont les résultats sont **expliqués** (SHAP). Le patient consulte ses propres données et télécharge son rapport PDF ; l'**administrateur** consulte les statistiques et le journal d'audit.

> **Outil d'aide à la décision.** Les résultats ne constituent ni un diagnostic ni un avis médical (voir « Limites connues »).

## Documentation

| Document | Contenu |
|---|---|
| [docs/DEPLOIEMENT.md](docs/DEPLOIEMENT.md) | Installation, configuration (`.env`), HTTPS, exploitation, sauvegarde, mise en production |
| [docs/GUIDE_UTILISATEUR.md](docs/GUIDE_UTILISATEUR.md) | Utilisation par rôle : patient, médecin, administrateur |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Schémas, flux, couches de sécurité, choix techniques |
| [docs/API.md](docs/API.md) | Endpoints REST, rôles, codes de réponse |
| [docs/RECETTE.md](docs/RECETTE.md) | Scénarios de validation de bout en bout et résultats |

## Architecture en bref

| Service | Technologie | Accès | Dépôt GitHub |
|---|---|---|---|
| Frontend + point d'entrée | Angular, servi par Nginx (HTTPS) | `https://localhost:4443` | `platform_frontend` |
| Backend | Spring Boot 4 / Java 21, JWT, Flyway | interne (`127.0.0.1:8082` en local) | `platform` |
| Service IA | FastAPI, XGBoost, SHAP (Python 3.12) | interne (`127.0.0.1:8001`) | `platform_ia` |
| Base de données | MySQL 8 | interne (`127.0.0.1:3306`) | ce dépôt : `platform_docker` |

Le navigateur ne parle qu'à **Nginx** : il sert l'application et transmet `/api/...` au backend. Détails dans [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

Dépôts : `https://github.com/khouloudabdelmlak24/<nom du dépôt>`

## Organisation des dossiers attendue

```
C:\Users\khoul\
├── Downloads\               <- ce dépôt (docker-compose.yml, .env, certs\)
│   ├── platform\            <- dépôt "platform" (backend)
│   └── frontend\            <- dépôt "platform_frontend"
└── ia_service\              <- dépôt "platform_ia"
```

## Démarrage rapide

Prérequis : **Docker Desktop** démarré, ports 4200, 4443 et 3306 libres (arrêter MySQL de XAMPP).

```powershell
cd C:\Users\khoul\Downloads
Copy-Item .env.example .env        # puis remplir les valeurs (voir docs/DEPLOIEMENT.md)
# générer le certificat HTTPS local (voir docs/DEPLOIEMENT.md, étape 3)
docker compose up --build -d
docker compose ps
```

Ouvrir `https://localhost:4443` (le navigateur signale le certificat auto-signé : « Paramètres avancés » puis « Continuer »).

Le premier démarrage crée un schéma vide : aucun compte n'existe. La création des premiers comptes est décrite dans [docs/DEPLOIEMENT.md](docs/DEPLOIEMENT.md). Les mots de passe des comptes de test ne sont **pas** publiés dans ce dépôt.

## Fonctionnalités

- Authentification JWT (jeton d'accès 15 min) avec jeton de renouvellement (7 jours, rotation, détection de rejeu).
- Rôles `PATIENT`, `DOCTOR`, `ADMIN`.
- Mesures de santé (tension, glycémie, cholestérol, poids, taille), statistiques et tendances.
- Mode de vie, alertes automatiques et acquittement par le médecin, conseils personnalisés.
- Prédiction du risque cardiovasculaire (XGBoost) avec explication SHAP.
- Rapport PDF par patient (profil, risque, mesures, mode de vie, conseils).
- Journal d'audit pour l'administrateur : filtres (action, utilisateur, période), pagination.

## Sécurité

- HTTPS, redirection HTTP vers HTTPS, en-têtes de sécurité (CSP, HSTS, `X-Frame-Options`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`).
- Verrouillage du compte après 5 échecs en 15 minutes (réponse 423).
- Limitation de débit par adresse IP (réponse 429).
- Secrets hors du code (fichier `.env` jamais versionné), compte MySQL dédié à l'application (sans droits administrateur).
- Clé d'API entre le backend et le service IA ; ports MySQL, IA et backend limités à `127.0.0.1`.
- Migrations de base versionnées (Flyway), Hibernate en mode `validate`.
- Profil Spring `prod` : messages d'erreur sans détails techniques, un seul endpoint de supervision (`/actuator/health`).

## Tests

| Suite | Commande | Résultat attendu |
|---|---|---|
| Backend (Java) | `.\mvnw.cmd test "-Dtest=*Test"` (dossier `platform`) | 48 tests, 0 échec |
| Service IA (Python) | `python -m pytest tests -v` (dossier `ia_service`) | 10 tests |
| Intégration continue | GitHub Actions sur `platform` et `platform_frontend` | vert |

Les 48 tests backend : règles d'alerte (12), moteur de recommandations (7), requêtes d'audit (5), connexion et verrouillage (6), jetons de renouvellement (5), limitation de débit (4), purge des jetons expirés (1), conversion du mode de vie pour le modèle (8).

## Modèle de machine learning

- Données : jeu public « Cardiovascular Disease dataset » (Kaggle), 68 677 lignes après nettoyage. Les fichiers de données ne sont **pas** versionnés.
- Modèle : XGBoost, 13 variables (âge, genre, taille, poids, IMC, tensions systolique et diastolique, pression pulsée, cholestérol, glycémie, tabac, alcool, activité physique).
- Performances sur le jeu de test : exactitude 0,733 ; précision 0,750 ; rappel 0,689 ; F1 0,719 ; AUC 0,800.
- Explicabilité : SHAP (les 5 facteurs les plus influents par prédiction).
- Niveaux de risque : **LOW** < 0,30 ; **MODERATE** < 0,60 ; **HIGH** sinon.

## Limites connues

- **Aide à la décision uniquement** : ni diagnostic, ni substitut à l'avis d'un médecin.
- **Seuils non validés médicalement** : 0,30 et 0,60 (niveaux de risque), seuils d'alerte et conseils du moteur de recommandations sont des choix de développement.
- **Données d'entraînement** : jeu public, pas de validation sur une population tunisienne ; le modèle peut mal généraliser.
- **Cholestérol et glycémie** : les valeurs en g/L sont converties en 3 catégories par seuils (cholestérol 2,0 et 2,4 ; glycémie 1,10 et 1,26), une approximation de l'échelle du jeu d'entraînement. Conséquence observée : l'explication SHAP peut indiquer qu'une glycémie élevée « diminue le risque » alors que le conseil la signale comme élevée. C'est un effet connu de ce jeu de données, pas une erreur de saisie.
- **Valeurs par défaut** : quand le mode de vie n'est pas renseigné (ou qu'une valeur d'alcool n'est pas reconnue), le service IA suppose non-fumeur, pas d'alcool, activité physique, glycémie normale. Le mode de vie saisi par le patient est transmis au modèle (tabac 0/1, alcool régulier ou quotidien = 1, activité faible = 0) ; il faut **relancer la prédiction** après l'avoir modifié.
- **Conseils** : ils sont recalculés après chaque prédiction ; après une nouvelle mesure ou une modification du mode de vie, ils suivent la dernière évaluation jusqu'à la prédiction suivante.
- **Certificat HTTPS** auto-signé en local : à remplacer par un certificat Let's Encrypt en production.
- **Limitation de débit** en mémoire : elle s'applique par instance du backend (pas de partage entre plusieurs instances).
- **CSP** : `'unsafe-inline'` est encore autorisé pour les scripts et styles.
- **Pas de changement de mot de passe ni de réinitialisation par email** dans l'interface.

## Avancement

- Sprint 1 : socle technique. Terminé.
- Sprint 2 : authentification JWT, rôles, tableaux de bord, journal d'audit. Terminé.
- Sprint 3 : modèle XGBoost + SHAP, service IA, intégration, historique, tests, Docker. Terminé.
- Sprint 4 : mesures, mode de vie, alertes, recommandations, graphiques, tests. Terminé.
- Sprint 5 : rapport PDF, écran d'audit admin, tests et intégration continue, verrouillage de compte, en-têtes de sécurité, clé d'API, refresh token, secrets externalisés. Terminé.
- Sprint 6 : compte MySQL dédié, migrations Flyway, profil prod, limitation de débit, purge des jetons, Nginx comme point d'entrée unique, HTTPS, recette, documentation. Finalisation en cours : recette ([docs/RECETTE.md](docs/RECETTE.md)), documentation, étiquette de version `v1.0`.
