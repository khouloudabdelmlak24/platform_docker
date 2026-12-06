# Guide utilisateur

La Plateforme Santé Digitale s'ouvre à l'adresse `https://localhost:4443` (en local). Le navigateur signale un certificat auto-signé : cliquez sur « Paramètres avancés », puis « Continuer vers localhost ».

> **Important.** Les résultats sont une **aide à la décision** et ne remplacent ni un diagnostic ni l'avis d'un médecin. En cas de symptôme (douleur dans la poitrine, gêne respiratoire, malaise), contactez un médecin ou les urgences sans attendre l'application.

## 1. Se connecter et se déconnecter

1. Ouvrez la page de connexion.
2. Saisissez votre email et votre mot de passe, puis « Se connecter ».
3. Vous arrivez sur le tableau de bord correspondant à votre rôle (patient, médecin ou administrateur).
4. Le bouton **Déconnexion** (en haut à droite) ferme votre session.

Bon à savoir :
- Votre session se renouvelle automatiquement pendant votre utilisation. Si elle expire, vous êtes renvoyé à la page de connexion.
- Après **5 mots de passe erronés** en 15 minutes, le compte est verrouillé temporairement : patientez 15 minutes.
- Si vous faites un très grand nombre de tentatives rapprochées, le service répond « trop de requêtes » : attendez environ une minute.

## 2. Espace patient

Après connexion, le tableau de bord patient affiche :

- **Mon profil** : identité, date de naissance, genre, adresse, contact d'urgence, antécédents, traitements en cours.
- **Télécharger mon rapport PDF** : génère un document avec votre profil, votre niveau de risque, vos mesures, votre mode de vie et vos conseils.
- **Mon niveau de risque cardiovasculaire** : un pourcentage et un niveau (faible, modéré, élevé), avec la date de l'évaluation, les **facteurs qui jouent en votre défaveur ou en votre faveur** (explication du modèle) et un message adapté.
- **Mes conseils** : recommandations personnalisées (tension, glycémie, cholestérol, poids, mode de vie). Elles sont indicatives.
- **Mes alertes** : messages automatiques quand une mesure sort des seuils.
- **Évolution** : graphiques et tendances de vos mesures.
- **Mon mode de vie** : tabac, activité physique, alcool, alimentation, sommeil. Renseignez-le : il influence l'évaluation.
- **Saisie d'une mesure** : tension systolique et diastolique, glycémie (g/L), cholestérol (g/L), poids (kg), taille (cm).

Valeurs acceptées pour une mesure : systolique 50 à 300, diastolique 30 à 200 (la systolique doit dépasser la diastolique), glycémie 0,2 à 6 g/L, cholestérol 0,5 à 6 g/L, poids 20 à 300 kg, taille 100 à 250 cm.

**Que faire si le niveau de risque est élevé ?** Prenez rendez-vous avec votre médecin pour un bilan. L'application n'établit aucun diagnostic.

## 3. Espace médecin

Le tableau de bord médecin comprend :

- **Centre d'alertes** : le nombre d'alertes en attente s'affiche dans une pastille rouge. Trois onglets : **À traiter**, **Traitées**, **Toutes**. Les alertes critiques sont en rouge, les avertissements en orange. Le bouton **Acquitter** marque une alerte comme traitée.
- **Statistiques** : nombre de patients et de profils complétés.
- **Liste des patients** : ouvrir un patient pour consulter ses mesures, son mode de vie, ses alertes et son historique de risque.
- **Prédiction** : lancer l'évaluation du risque d'un patient (le résultat est enregistré et expliqué par les cinq facteurs les plus influents).
- **Rapport** : le bouton **PDF** de chaque ligne télécharge le rapport du patient. Il se trouve dans la dernière colonne du tableau : réduisez le zoom du navigateur (`Ctrl` + `-`) si la colonne est cachée.

Conseil : relancez la prédiction après de nouvelles mesures importantes ou une modification du mode de vie du patient. Le niveau de risque, les facteurs et les conseils (recalculés à chaque prédiction) reflètent alors la situation actuelle.

## 4. Espace administrateur

- **Statistiques** : nombre d'utilisateurs, de médecins et de patients.
- **Journal d'activité (audit)** : les actions enregistrées par l'application (connexion `LOGIN`, déconnexion `LOGOUT`, échec de connexion `LOGIN_FAILED`, prédiction `PREDICTION_EXECUTED`, rapport PDF `EXPORT_REPORT`, et les autres actions sensibles) avec la date, l'utilisateur, l'action, la ressource, les détails et l'adresse IP.
- **Barre de filtres** (toujours visible au-dessus du tableau) :
  - **Action** : liste déroulante (par exemple `LOGIN`, `LOGOUT`, `LOGIN_FAILED`, `EXPORT_REPORT`) ;
  - **Utilisateur** : recherche partielle par email, validée par Entrée ;
  - **Période** : **Tout**, **Aujourd'hui**, **7 jours** ou **30 jours** (un second clic sur la période active la retire) ;
  - **Échecs de connexion** : raccourci qui ne garde que les tentatives de connexion échouées (un second clic le retire) ;
  - **Réinitialiser** : apparaît dès qu'un filtre est actif et remet le journal complet.

  Les filtres s'appliquent immédiatement et peuvent se combiner. Le nombre de résultats s'affiche à droite de la barre.
- **Pagination** : « Précédent » et « Suivant » sous le tableau (20 entrées par page).

Astuce : le bouton « Échecs de connexion » permet de repérer en un clic des tentatives d'accès suspectes.

## 5. Questions fréquentes

| Question | Réponse |
|---|---|
| Le navigateur affiche « Connexion non sécurisée » | En local, le certificat est auto-signé : continuez via « Paramètres avancés ». En production, un certificat reconnu est installé. |
| J'ai oublié mon mot de passe | La réinitialisation par email n'existe pas encore : contactez l'administrateur. |
| L'explication indique que ma glycémie « joue en ma faveur » alors qu'elle est élevée | Limite connue du modèle (voir README, « Limites connues »). Fiez-vous aux alertes et à l'avis de votre médecin. |
| Une page semble ancienne | Rechargez en forçant : `Ctrl+F5`. |
