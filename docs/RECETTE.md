# Compte rendu de recette (Sprint 6)

**Date :** 6 décembre 2026
**Environnement :** Docker Compose en local, accès via `https://localhost:4443` (Nginx, certificat auto-signé), profil Spring `prod`.
**Comptes utilisés :** comptes de test (administrateur, médecin, patients) avec un mot de passe temporaire communiqué séparément. Un compte `test.nginx@example.com` a servi aux essais d'API.

Légende : ✅ validé · ⏳ à compléter (capture ou résultat à ajouter) · ⚠ anomalie constatée

## 1. Infrastructure et sécurité réseau

| Réf. | Scénario | Résultat attendu | Résultat obtenu | Statut |
|---|---|---|---|---|
| I1 | `curl -I http://localhost:4200` | 301 vers `https://localhost:4443/` | 301, `Location: https://localhost:4443/` | ✅ |
| I2 | `curl -k -I https://localhost:4443` | 200 avec les en-têtes de sécurité, chacun une seule fois | 200 ; `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, `Content-Security-Policy`, `Strict-Transport-Security` présents | ✅ |
| I3 | Connexion via Nginx (`/api/auth/login`) | 200 | 200 | ✅ |
| I4 | Connexion HTTPS depuis le navigateur | Pas d'erreur CORS ni CSP | Après correction (voir section 5), connexion et appels `/api` en 200 | ✅ |
| I5 | Redémarrage complet (`docker compose restart`) | Les 4 conteneurs repartent | `sante_mysql` et `sante_ia` en `healthy`, `sante_backend` et `sante_frontend` en `Up` | ✅ |
| I6 | Données conservées après redémarrage | Profil et risque du patient toujours affichés | Après le redémarrage complet : profil, 9 mesures datant de septembre à décembre, et risque de Sami (71 %) toujours affichés (tableau de bord et PDF) | ✅ |

## 2. Authentification et contrôle d'accès

| Réf. | Scénario | Résultat attendu | Résultat obtenu | Statut |
|---|---|---|---|---|
| A1 | Connexion administrateur, médecin, patient | Chaque rôle arrive sur son tableau de bord | Trois tableaux de bord affichés (captures) | ✅ |
| A2 | Création d'un compte patient | Compte créé | Déclaré réalisé | ✅ |
| A3 | Mauvais mot de passe | 401 ; échec tracé dans l'audit | Entrée `LOGIN_FAILED` « échec 1 sur 5 » visible dans le journal | ✅ |
| A4 | Accès sans jeton à une route admin | 401 | 401 (script R3) | ✅ |
| A5 | Patient sur une route admin | 403 | 403 (script R4) | ✅ |
| A6 | Rotation du refresh token : ancien jeton rejoué | 200 puis 401 | 200 puis 401 (script R6a et R6b) | ✅ |
| A7 | Verrouillage après 6 échecs consécutifs | 423 | 423 (script R8) ; mécanisme aussi couvert par 6 tests unitaires | ✅ |
| A8 | Limitation de débit (100 requêtes rapprochées) | 401 puis 429 | 20 réponses 401, puis 80 réponses 429 | ✅ |

## 3. Fonctionnalités métier

| Réf. | Scénario | Résultat attendu | Résultat obtenu | Statut |
|---|---|---|---|---|
| F1 | Patient : niveau de risque | Pourcentage, niveau et facteurs affichés | 84 %, « Risque élevé » (avant correction N7) ; 71 %, « Risque élevé » après correction. Facteurs en faveur : âge, pression pulsée ; facteurs défavorables : tension systolique, activité physique, IMC (la glycémie n'apparaît plus parmi les facteurs favorables) | ✅ |
| F2 | Patient : rapport PDF | PDF téléchargé avec profil, risque, mesures, mode de vie, conseils | PDF généré (2 pages), conseils cohérents avec le risque après correction N1 | ✅ |
| F3 | Médecin : centre d'alertes | Alertes critiques et avertissements, bouton Acquitter | 11 alertes à traiter, dont au moins une critique | ✅ |
| F4 | Médecin : rapport PDF d'un patient | Bouton PDF présent et téléchargement | Rapport téléchargé depuis le compte médecin et ouvert (confirmé) ; l'export est tracé dans l'audit (`EXPORT_REPORT`) | ✅ |
| F5 | Administrateur : statistiques | Utilisateurs, médecins, patients | 7 utilisateurs, 1 médecin, 5 patients | ✅ |
| F6 | Administrateur : journal d'audit | Entrées `LOGIN`, `LOGOUT`, `LOGIN_FAILED` | 221 entrées ; actions visibles | ✅ |
| F7 | Administrateur : filtres du journal (action, utilisateur, période) | Tableau filtré, compteur de résultats | Action `EXPORT_REPORT` + période 30/11 → 06/12 : tableau filtré, 13 entrées (validé avec la première version à panneau). Version finale : barre de filtres toujours visible (liste d'actions, recherche d'utilisateur, périodes Tout / Aujourd'hui / 7 jours / 30 jours, raccourci « Échecs de connexion », Réinitialiser), validée | ✅ |

## 4. Tests automatiques

| Réf. | Suite | Résultat attendu | Résultat obtenu | Statut |
|---|---|---|---|---|
| T1 | Backend : `.\mvnw.cmd test "-Dtest=*Test"` | 48 tests, 0 échec | 40 tests validés en local avant les corrections N1 et N7 ; CI backend vert après ajout de `LifestyleMapperTest` (48 tests, confirmé dans le journal du CI) | ✅ |
| T2 | Service IA : `python -m pytest tests -v` | 10 tests | `10 passed, 1 warning in 32.98s` | ✅ |
| T3 | GitHub Actions (`platform`, `platform_frontend`) | Vert | `platform` : CI backend vert (`da6fd96`, `2f030e4`) ; `platform_frontend` : CI frontend vert (#5 `7b0e7f9` filtres d'audit, #6 `a5a3e2b` HTTPS) | ✅ |
| T4 | Script de recette PowerShell (R1 à R8) | 100 % `[OK]` | 15 vérifications `[OK]` : connexion, mauvais mot de passe, sans jeton, rôle interdit, rotation du refresh token, six en-têtes de sécurité, verrouillage de compte | ✅ |

## 5. Anomalies constatées pendant la recette

| Réf. | Anomalie | Cause | Traitement | Statut |
|---|---|---|---|---|
| N1 | Le rapport PDF affichait un conseil « risque faible » alors que le risque était de 84 % | Les conseils n'étaient recalculés que sur demande ; après une prédiction, les anciens restaient en base et le PDF les lisait | `runPrediction` appelle maintenant `regenerate` : les conseils suivent toujours la dernière évaluation. Vérifié : le PDF indique « risque élevé : prenez rendez-vous avec votre médecin » | ✅ corrigée |
| N2 | L'explication SHAP indique que la glycémie « diminue le risque » (valeur de 1,50 g/L) alors que le conseil la signale élevée | Glycémie convertie en 3 catégories pour correspondre au jeu d'entraînement ; effet connu de ce jeu de données | Documentée comme limite connue ; à revoir avec un spécialiste | ⚠ ouverte |
| N3 | Connexion en HTTPS : 403 « Invalid CORS request » | Nginx transmettait `Host` sans le port, et l'origine `https://localhost:4443` n'était pas autorisée | `proxy_set_header Host $http_host` dans `nginx.conf` et variable `APP_CORS_ALLOWED_ORIGINS` dans `docker-compose.yml` | ✅ corrigée |
| N4 | Connexion impossible avec l'adresse Gmail | Le compte n'existait pas dans la base Docker | Compte administrateur réel : `admin@sante.tn` ; mot de passe réinitialisé | ✅ corrigée |
| N5 | Un 400 « email et mot de passe obligatoires » lors d'un essai PowerShell | Variable réservée `$pwd` utilisée dans le script de test | Script de test corrigé (autre nom de variable) | ✅ corrigée |
| N6 | `Permissions-Policy` supprimé par erreur lors de la réécriture de `nginx.conf` | Fichier réécrit sans cet en-tête | En-tête rétabli et vérifié par `curl -I` | ✅ corrigée |
| N7 | Le mode de vie du patient (tabac, alcool, activité physique) n'était pas transmis au modèle | Le `PredictRequest` ne renseignait pas ces trois champs ; le service IA appliquait ses valeurs par défaut | Nouvelle classe `LifestyleMapper` (8 tests) et branchement dans `RiskAssessmentService`. Vérifié : le score de Sami passe de 65 % à 71 % et « Activité physique : augmente le risque » apparaît parmi les facteurs | ✅ corrigée |

## 6. Conclusion

Les points de sécurité et d'infrastructure sont validés : HTTPS, redirection, en-têtes, point d'entrée unique, limitation de débit, journal d'audit, 48 tests unitaires backend, 10 tests IA, intégration continue verte sur les dépôts backend et frontend. Tous les scénarios de la recette sont validés. Les anomalies N1 (conseils périmés dans le PDF) et N7 (mode de vie non transmis au modèle) ont été corrigées. Reste ouverte l'anomalie N2 (explication SHAP de la glycémie), qui relève du jeu de données d'entraînement : elle est documentée comme limite connue et doit être expliquée explicitement avant toute utilisation autre que la démonstration académique.

Rappel : le projet est un **prototype académique**. Les seuils, les conseils et le modèle n'ont pas été validés médicalement.
