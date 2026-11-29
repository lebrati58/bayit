# BAYIT
Site statique mobile pour les olim déjà en Israël qui cherchent leur lieu de vie.

## Utilisation
Ouvrir index.html ou servir le dossier avec `python3 -m http.server 8080`.
Aucune dépendance, aucune clé API, aucun backend. Compatible GitHub Pages.

## Fonctionnement
Questionnaire en huit étapes, validation, navigation arrière, bilan personnalisé selon les priorités, export texte et demande par brouillon e-mail à lebrati@gmail.com. Les réponses restent en mémoire dans l’onglet et disparaissent au rechargement. Aucun envoi automatique ni stockage serveur.

Il s’agit d’un conseiller guidé à règles, pas d’un modèle IA. Il ne classe pas de villes à partir de données inventées. Les quartiers, prix, écoles, visites, financements et départs doivent être vérifiés humainement. Aucun départ réservable n’est annoncé.

## Publication GitHub Pages
Créer un dépôt dédié, déposer index.html, style.css, app.js, .nojekyll. Dans Settings > Pages : Deploy from a branch, main, /(root).

## Évolutions
Ajouter une base documentée des quartiers et des départs réels ; connecter un backend privé pour gérer les demandes et la disponibilité. Ne jamais publier de réponses clients dans le dépôt.
