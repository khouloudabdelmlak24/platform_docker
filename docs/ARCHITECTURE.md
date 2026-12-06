# Architecture

Les schémas ci-dessous sont écrits en [Mermaid](https://mermaid.js.org/) : GitHub les affiche directement.

## 1. Vue d'ensemble

```mermaid
flowchart LR
    U[Navigateur<br/>patient / médecin / admin] -- HTTPS 4443 --> N

    subgraph Docker["Réseau Docker (docker compose)"]
        N["Nginx (frontend)<br/>Angular + proxy /api<br/>en-têtes de sécurité"]
        B["Backend<br/>Spring Boot 4 / Java 21<br/>JWT, rôles, Flyway"]
        I["Service IA<br/>FastAPI + XGBoost + SHAP"]
        M[("MySQL 8<br/>sante_digitale_v2")]
        N -- "/api/* (HTTP interne)" --> B
        B -- "JDBC (compte dédié)" --> M
        B -- "HTTP + X-API-Key" --> I
    end
```

Principes :
- **Un seul point d'entrée public** : Nginx. Le navigateur n'appelle jamais directement le backend, ce qui supprime les problèmes de CORS (même origine) et centralise les en-têtes de sécurité.
- Le backend, le service IA et MySQL ne sont exposés que sur `127.0.0.1` de la machine hôte (utile pour les tests), et uniquement sur le réseau Docker pour les autres services.
- Le service IA n'est pas appelable sans la clé `X-API-Key`.

## 2. Services et responsabilités

| Composant | Responsabilités |
|---|---|
| **Nginx / Angular** | Interface (composants standalone), intercepteur HTTP qui ajoute le JWT et renouvelle la session sur une réponse 401, redirection HTTP vers HTTPS, en-têtes de sécurité, proxy `/api/` |
| **Backend Spring Boot** | Authentification (JWT, refresh token), autorisation par rôle, mesures, alertes, recommandations, rapport PDF (OpenPDF), audit, appel du service IA, limitation de débit, purge des jetons |
| **Service IA FastAPI** | Chargement du modèle XGBoost, prédiction du score, explication SHAP, informations du modèle, contrôle de la clé d'API |
| **MySQL** | Persistance ; schéma géré par les migrations Flyway ; compte applicatif sans droits d'administration |

## 3. Parcours d'une prédiction

```mermaid
sequenceDiagram
    actor M as Médecin
    participant N as Nginx
    participant B as Backend
    participant I as Service IA
    participant D as MySQL

    M->>N: POST /api/... (JWT)
    N->>B: transmet (Host, X-Forwarded-*)
    B->>B: vérifie le JWT et le rôle DOCTOR
    B->>D: lit mesures et mode de vie
    B->>I: PredictRequest + X-API-Key
    I->>I: XGBoost (score) + SHAP (facteurs)
    I-->>B: score, niveau, facteurs
    B->>D: enregistre l'évaluation et les conseils
    B->>D: écrit une ligne d'audit
    B-->>N: résultat JSON
    N-->>M: affichage (score, niveau, facteurs)
```

## 4. Authentification et sessions

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant F as Angular
    participant B as Backend
    participant D as MySQL

    U->>F: email + mot de passe
    F->>B: POST /api/auth/login
    B->>D: vérifie (BCrypt), compteur d'échecs, verrouillage
    B-->>F: jeton d'accès (15 min) + refresh token (7 jours)
    F->>B: requêtes avec Authorization: Bearer
    B-->>F: 401 (jeton expiré)
    F->>B: POST /api/auth/refresh
    B->>D: remplace le refresh token (rotation)
    B-->>F: nouveau couple de jetons
    Note over B,D: Un refresh token déjà utilisé est refusé (401) :<br/>détection de rejeu
```

Détails :
- Le **refresh token** est une valeur aléatoire opaque : seule son empreinte SHA-256 est stockée.
- Après **5 échecs** en 15 minutes, le compte est verrouillé (423).
- Un job planifié purge les refresh tokens expirés.

## 5. Couches de sécurité

| Couche | Mesure |
|---|---|
| Réseau | Seul Nginx est public ; MySQL, IA et backend sur `127.0.0.1` ; réseau Docker interne |
| Transport | HTTPS (TLS 1.2 et 1.3), redirection HTTP vers HTTPS, HSTS |
| Navigateur | CSP, `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy`, `Permissions-Policy` |
| Application | JWT court, refresh avec rotation, rôles `PATIENT` / `DOCTOR` / `ADMIN`, vérification que le patient n'accède qu'à ses données |
| Anti-abus | Verrouillage de compte, limitation de débit par IP (429) |
| Inter-services | Clé d'API entre backend et service IA |
| Données | Mots de passe BCrypt, compte MySQL dédié, secrets hors du code (`.env`) |
| Traçabilité | Journal d'audit (connexions, échecs, actions sensibles, adresse IP) consultable par l'administrateur |
| Qualité | 40 tests unitaires backend, 10 tests IA, intégration continue |

Note sur l'adresse IP : derrière Nginx, le backend lit l'IP du visiteur grâce aux en-têtes `X-Forwarded-For`. En local avec Docker Desktop, l'adresse affichée est souvent celle de la passerelle (`172.18.0.1`) : c'est normal.

## 6. Données

Tables principales (schéma créé par la migration Flyway `V1__schema_initial.sql`) : utilisateurs et rôles, patients, mesures, mode de vie, évaluations de risque, recommandations, alertes, journal d'audit, refresh tokens.

Hibernate est en mode `validate` : il vérifie que le schéma correspond aux entités mais ne le modifie jamais. Toute évolution du schéma passe par une **nouvelle migration** (`V2__...sql`, `V3__...sql`).

## 7. Choix techniques

| Choix | Raison |
|---|---|
| Nginx comme point d'entrée unique | Même origine (pas de CORS à ouvrir), en-têtes de sécurité centralisés, HTTPS terminé à un seul endroit |
| FastAPI séparé pour l'IA | Écosystème Python (XGBoost, SHAP) isolé du backend Java, redéployable seul |
| XGBoost + SHAP | Bon compromis performance / explicabilité pour des données tabulaires de santé |
| JWT court + refresh avec rotation | Limite l'impact d'un jeton volé |
| Flyway + `ddl-auto=validate` | Schéma reproductible et versionné, pas de modification silencieuse |
| Docker Compose | Environnement identique pour le développement, la recette et la démonstration |
| GitHub Actions | Les tests tournent à chaque `push` |

## 8. Dépôts

| Dépôt | Contenu |
|---|---|
| `platform` | Backend Spring Boot et tests |
| `platform_frontend` | Application Angular, `nginx.conf`, Dockerfile |
| `platform_ia` | Service FastAPI, modèle, tests |
| `platform_docker` | `docker-compose.yml`, `.env.example`, README et documentation |
