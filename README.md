# Quiz Camembert

Jeu de culture générale pour 2 à 6 équipes, pensé pour la voiture.

- Le nombre d'équipes (2 à 6) et leurs noms se choisissent au début de la partie.
- Des sons sont joués pour une bonne réponse, une mauvaise réponse, un camembert gagné et la victoire. Ils sont synthétisés par le navigateur (aucun fichier audio) et se coupent avec le bouton « Son » en bas de page.

## Publier sur GitHub Pages

1. Créer un dépôt GitHub et y déposer `index.html` et `questions.txt` à la racine.
2. Dans le dépôt : Settings → Pages → Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. Le jeu est accessible à l'adresse `https://<ton-compte>.github.io/<nom-du-depot>/`.

Pour tester en local : `python3 -m http.server` dans le dossier, puis ouvrir http://localhost:8000.

## Ajouter des questions

Une ligne par question dans `questions.txt`, champs séparés par `|` :

```
Thème|Niveau|Question|Bonne réponse|Mauvaise 1|Mauvaise 2|Mauvaise 3|Explication (facultative)
```

- Thèmes : Sport, Cinéma, Sciences, Nature, Histoire, Géographie, Culture geek
- Niveau : `N` (questions normales) ou `C` (question camembert)
- Le jeu mélange l'ordre des réponses. Quand toutes les questions d'un thème ont été posées, il les repropose.

## Réglage

Dans `index.html`, `REJOUE_APRES_CAMEMBERT = true` permet à l'équipe qui gagne un camembert de rejouer tout de suite (par défaut, la main passe à l'autre équipe).
