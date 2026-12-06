# Documentation de l'API

URL de base (en local, via Nginx) : `https://localhost:4443/api`.
Format : JSON, encodage UTF-8. Dates au format `yyyy-MM-dd`.

## Authentification

Toutes les routes, sauf `/api/auth/*`, exigent l'en-tête :

```
Authorization: Bearer <jeton d'accès>
```

Le jeton d'accès dure **15 minutes**. Le jeton de renouvellement (refresh token) dure **7 jours** et ne sert qu'une fois (rotation).

| Méthode | URL | Corps | Réponse |
|---|---|---|---|
| POST | `/api/auth/register` | `firstName`, `lastName`, `email`, `password`, `role` | Compte créé |
| POST | `/api/auth/login` | `{ "email", "password" }` | `{ "token", "refreshToken", ... }` |
| POST | `/api/auth/refresh` | `{ "refreshToken" }` | nouveau couple `token` + `refreshToken` ; l'ancien refresh token est invalidé |
| POST | `/api/auth/logout` | `{ "refreshToken" }` | révoque la session |

## Codes de réponse communs

| Code | Signification |
|---|---|
| 200 / 201 | Succès |
| 400 | Requête invalide ; le corps liste les champs fautifs : `{"status":400,"message":"...","fields":{"email":"..."}}` |
| 401 | Non authentifié : jeton absent, expiré ou invalide ; identifiants incorrects ; refresh token déjà utilisé |
| 403 | Authentifié mais rôle ou ressource non autorisé (par exemple un patient sur une route d'administration) ; origine CORS refusée |
| 423 | Compte temporairement verrouillé (5 échecs en 15 minutes) |
| 429 | Trop de requêtes depuis cette adresse IP |
| 503 | Service IA indisponible |

## Patients : mesures, mode de vie, alertes, conseils

Rôles : le **patient** n'accède qu'à ses propres données ; le **médecin** accède à ses patients.

| Méthode | URL | Rôles | Description |
|---|---|---|---|
| GET | `/api/patients/{id}/measurements?from=&to=` | Patient (le sien), Médecin | Mesures, filtre par dates |
| PUT / DELETE | `/api/patients/{id}/measurements/{mid}` | Patient (le sien), Médecin | Modifier ou supprimer une mesure |
| GET | `/api/patients/{id}/measurements/stats` | Patient (le sien), Médecin | Moyennes, min, max et tendances |
| GET / PUT | `/api/patients/{id}/lifestyle` | Patient (le sien), Médecin | Mode de vie |
| GET | `/api/patients/{id}/alerts?acknowledged=` | Patient (le sien), Médecin | Alertes d'un patient |
| GET / POST | `/api/patients/{id}/recommendations` | Patient (le sien), Médecin | Lire ou recalculer les conseils |
| GET | `/api/patients/{id}/report` | Patient (le sien), Médecin | Rapport PDF (`application/pdf`) |

La prédiction du risque (réservée au médecin) est portée par le contrôleur de prédiction du backend ; la liste complète des routes se vérifie dans le code (`controller/`).

Validation des mesures : systolique 50 à 300, diastolique 30 à 200 (systolique supérieure à diastolique), glycémie 0,2 à 6 g/L, cholestérol 0,5 à 6 g/L, poids 20 à 300 kg, taille 100 à 250 cm.

## Médecin

| Méthode | URL | Description |
|---|---|---|
| GET | `/api/doctor/alerts?acknowledged=` | Centre d'alertes |
| GET | `/api/doctor/alerts/count` | Nombre d'alertes non traitées |
| PATCH | `/api/doctor/alerts/{id}/acknowledge` | Acquitter une alerte |

## Administrateur

| Méthode | URL | Description |
|---|---|---|
| GET | `/api/admin/stats` | `{ totalUsers, totalPatients, totalDoctors }` |
| GET | `/api/admin/audit-logs` | Journal d'audit paginé |
| GET | `/api/admin/audit-logs/actions` | Liste des types d'action (pour le filtre) |

Paramètres de `/api/admin/audit-logs` (tous facultatifs) : `action`, `email` (recherche partielle), `from` et `to` (`yyyy-MM-dd`), `page` (à partir de 0), `size` (20 par défaut).

Réponse :

```json
{
  "content": [
    { "id": 1, "action": "LOGIN", "resource": "User", "details": "Connexion réussie",
      "ipAddress": "172.18.0.1", "timestamp": "2026-12-06T16:19:00",
      "userEmail": "admin@sante.tn", "userName": "admin admin" }
  ],
  "page": 0, "size": 20, "totalElements": 221, "totalPages": 12
}
```

Le journal ne renvoie jamais de mot de passe ni de hachage.

## Supervision

| URL | Description |
|---|---|
| `/actuator/health` | État du backend (seul endpoint de supervision exposé en profil `prod`) |

## Service IA (interne)

Appelé uniquement par le backend, avec l'en-tête `X-API-Key`. Routes publiques sans clé : `/`, `/health`, `/docs`, `/redoc`, `/openapi.json`.

| Méthode | URL | Description |
|---|---|---|
| GET | `/health` | État du service |
| POST | `/predict` | Score, niveau (`LOW` / `MODERATE` / `HIGH`), facteurs SHAP principaux |
| POST | `/explain` | Facteurs SHAP détaillés |
| GET | `/docs` | Documentation interactive (Swagger) |

## Exemple : connexion et appel authentifié (PowerShell)

```powershell
$login = @{ email = "admin@exemple.tn"; password = "VOTRE_MOT_DE_PASSE" } | ConvertTo-Json -Compress
$r = Invoke-RestMethod -Uri "http://localhost:8082/api/auth/login" -Method POST -ContentType "application/json" -Body $login
Invoke-RestMethod -Uri "http://localhost:8082/api/admin/stats" -Headers @{ Authorization = "Bearer $($r.token)" }
```

(En local, le port 8082 du backend n'est accessible que depuis la machine. Via Nginx, utilisez `https://localhost:4443`.)
