# Mémo Projet

Dernière mise à jour : 2026-04-29

## Usage

Au début d'une nouvelle session, demander explicitement de lire ce fichier avant de modifier le projet.

## Projet

Simulateur de lentille mince pour un TP d'optique.

Fichier principal actuel :
- `simulateur_lentille_mince.html`

Documents de partage :
- `LICENSE.md` : licence pédagogique non commerciale.
- `NOTICE.md` : notice d'attribution.
- `GUIDE_VERSIONNAGE.md` : historique des versions, archives et hashes SHA-256.

## Priorités

- Priorité à la justesse physique du rendu.
- L'esthétique est utile, mais ne doit pas contredire la physique.
- Les tailles affichées doivent être cohérentes avec les distances, les angles apparents et le zoom.

## Convention physique stable

- Axe optique horizontal, lentille centrée en `x = 0`.
- Les positions affichées sont signées et exprimées en cm :
  - `x_obj < 0` pour un objet réel placé à gauche de la lentille ;
  - `x_im > 0` pour une image réelle à droite de la lentille ;
  - `x_im < 0` pour une image virtuelle à gauche de la lentille ;
  - `x_oeil > 0` pour l'œil placé à droite de la lentille.
- La focale signée vaut `f > 0` pour une lentille convergente et `f < 0` pour une lentille divergente.
- La distance objet positive utilisée par le calcul interne est `do = -x_obj`.
- Ne pas mélanger une position signée (`x_obj`, `x_im`, `x_oeil`) avec une distance positive (`do`) dans une même formule sans conversion explicite.

## Équations de référence

- Forme signée Descartes :
  `1/f = 1/x_im - 1/x_obj`
- Forme avec distance objet positive :
  `1/f = 1/x_im + 1/do`
- Position image :
  `x_im = 1 / (1/f - 1/do)`
- Grandissement transversal :
  `gamma = x_im / x_obj = -x_im / do`
- Hauteur image géométrique :
  `h_im = gamma * h_obj`
- Objet au foyer objet :
  si `do = f` pour une lentille convergente, alors `x_im` tend vers l'infini.

## Vue œil

- La vue "à travers la lentille" doit être basée sur la pente du rayon émergent qui arrive effectivement dans l'œil, pas sur une règle graphique indépendante.
- Pour un point objet `(x_obj, y)` et un œil en `x_oeil`, la pente angulaire du rayon arrivant dans l'œil est :
  `p = y / (x_obj - x_oeil * (1 + x_obj / f))`
- Le dénominateur de cette expression vaut zéro quand l'œil est sur le plan d'une image réelle : la taille apparente diverge.
- Image à l'infini : la taille apparente reste déterminée par l'angle du rayon émergent.
- Image virtuelle : l'image doit apparaître droite ; sa taille apparente est déterminée par la pente du rayon arrivant à l'œil, équivalente à la taille de l'image virtuelle divisée par la distance angulaire œil-image virtuelle.
- Image réelle située au-delà de l'œil : elle apparaît droite tant que l'œil n'a pas dépassé le plan image.
- Image réelle située avant l'œil : elle apparaît renversée après le croisement des rayons.
- Dans une lentille convergente, on doit retrouver deux divergences visibles dans la vue œil :
  - quand le plan image réel traverse la position de l'œil ;
  - quand l'objet tend vers le foyer objet depuis la gauche.

## Décisions de rendu déjà prises

- L'image dessinée de la bougie remplace le traitillé rouge redondant dans la scène.
- La bougie imagée dans la scène doit respecter la bonne échelle par rapport au zoom et à la scène.
- La taille centrale de l'image sur l'écran 2D est donnée par la projection du rayon passant par le centre de la lentille :
  `h_ecran = h_obj * x_ecran / x_obj`.
- Pour un objet réel à gauche et un écran à droite, cette hauteur est négative : l'image sur l'écran doit être renversée.
- Le rendu de l'écran 2D modélise la défocalisation par une PSF disque uniforme normalisée, aussi appelée cercle de confusion, plutôt que par un flou gaussien.
- L'image nette temporaire est dessinée avec le grandissement effectif `gamma_eff = gamma * x_ecran / x_im`.
- Le rayon du disque de confusion vaut `abs((x_ecran - x_im) / x_im) * ouverture / 2`.
- Quand l'écran se rapproche de la lentille, la taille de la tache tend vers la taille de l'ouverture de la lentille, au lieu de s'écraser en ligne ou de disparaître.
- Le noyau disque doit être normalisé pour conserver approximativement l'énergie lumineuse totale ; `screenExposure` est seulement un réglage d'affichage, pas une correction physique dépendante de la distance.
- Dans la vue œil, la lentille et l'image doivent être comparées sur une même échelle angulaire.
- La déformation oblique artificielle de la bougie dans la vue œil a été retirée.
- La vue œil montre aussi l'ouverture utile de la lentille pour aider à comparer les proportions.
- Le texte descriptif de la vue œil est affiché sous la fenêtre, hors du rendu de la lentille, pour ne pas gêner la lecture.
- L'écran 2D est masqué par défaut et peut être déplacé indépendamment de la position de l'œil.
- Quand l'écran est placé entre la lentille et une image réelle, l'image devient floue mais la luminosité totale doit rester beaucoup plus stable ; au-delà du plan image, une partie de la lumière peut encore sortir de la surface de l'écran.

## Cas tests de référence

- Objet à `x_obj = -2f` avec lentille convergente : image à `x_im = +2f`, renversée, même taille.
- Objet à `x_obj = -f` avec lentille convergente : image à l'infini.
- Objet entre la lentille et le foyer objet d'une lentille convergente : image virtuelle à gauche, droite et agrandie.
- Lentille divergente avec objet réel à gauche : image virtuelle à gauche, droite et réduite.
- Quand l'image réelle traverse l'œil, la vue œil diverge, puis l'image vue change d'orientation après le croisement.
- Quand l'œil est exactement sur le plan d'une image réelle, la taille apparente diverge.
- Pour comparer la lentille et l'image dans la vue œil, utiliser des angles vus depuis l'œil :
  `angle ≈ hauteur / distance à l'œil` pour les petits angles.

## Points à vérifier quand on modifie le projet

- Vérifier les cas limites près du foyer.
- Vérifier le signe de l'orientation dans la vue œil.
- Vérifier que la taille de l'image dans la scène suit bien le zoom.
- Vérifier que la vue œil reste lisible quand l'œil est très proche de la lentille ou du plan image.
- Vérifier qu'aucune valeur `NaN` ou `Infinity` brute ne casse l'affichage dans les cas limites.

## Conseils d'entretien

- Mettre à jour ce fichier après chaque décision physique ou graphique importante.
- Remplacer les anciennes règles devenues fausses au lieu d'empiler l'historique.
- Ajouter un cas test court lorsqu'un bug subtil est corrigé.
