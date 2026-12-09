# Progress

Application web locale de suivi d'objectifs.

## Lancer l'application
Ouvrir `index.html` dans un navigateur récent (Chrome, Edge, Firefox).

Aucune dépendance ni serveur n'est nécessaire.

## Fonctionnalités
- Grille mensuelle : objectifs en lignes, jours en colonnes.
- Objectifs quotidiens : neutre → réussi (+1) → échoué (-1) → neutre.
- Objectifs hebdomadaires : compteur de réalisations par semaine ; +1 si la cible est atteinte, -1 à la fin de la semaine si elle ne l'est pas.
- Tableau de bord, scores, taux de réussite, historique.
- Sauvegarde locale automatique et import/export JSON.

## Données
Les données sont stockées dans le `localStorage` du navigateur. Elles restent sur cet appareil et dans ce navigateur. Utiliser **Exporter** régulièrement pour créer une sauvegarde JSON.

## Publier avec GitHub Pages
1. Créer un dépôt GitHub et y déposer `index.html` (ou tout le dossier).
2. Ouvrir Settings → Pages.
3. Choisir `Deploy from a branch`, sélectionner `main` et `/ (root)`.
4. Enregistrer. GitHub Pages publiera l'application.

## Règles de notation
- Objectif quotidien renseigné : +1 si réussi, -1 si échoué.
- Objectif quotidien non renseigné : en attente, aucun point.
- Objectif hebdomadaire : saisir le nombre de réalisations. +1 dès que la cible est atteinte ; sinon -1 lorsque le dimanche de la semaine est passé.
- Les semaines sont calculées du lundi au dimanche.
- Les objectifs sont définis séparément pour chaque mois.
