# Simulateur de lentille mince

Ce simulateur interactif en français est conçu pour les travaux pratiques d’optique géométrique. Il permet d’explorer la formation d’une image par une lentille mince convergente ou divergente, de suivre les rayons lumineux et de comparer l’image sur un écran avec la vue à travers la lentille.

**[Ouvrir le simulateur en ligne](https://simulateurlentille.netlify.app/)**

![Une lentille convergente forme sur un écran une image renversée de la bougie. Le panneau indique un grandissement de −1.](docs/simulateur-lentille.png)

*Capture du site en ligne. Avec une focale de 21 cm et un objet à 42 cm de la lentille, l’écran placé à 42 cm de l’autre côté reçoit une image nette, renversée et de même taille.*

## Démarrer

Télécharge ou clone le dépôt, puis ouvre `index.html` dans ton navigateur. La simulation fonctionne hors ligne et sans installation.

## Explorer la simulation

- Choisis un type de lentille, règle la focale et fais glisser la bougie pour observer le trajet des rayons et la formation de l’image.
- Active **Montrer l’écran**, puis déplace l’écran pour repérer la position où une image réelle est nette.
- Déplace l’œil pour observer la **Vue à travers la lentille**. Le panneau **Informations optiques** indique notamment la position de l’image, son type et le grandissement.

## Modèle optique

Le simulateur utilise le modèle de la lentille mince dans l’approximation de Gauss, pour des rayons proches de l’axe optique et peu inclinés. Les positions sont mesurées en centimètres depuis le centre de la lentille, sur un axe orienté de gauche à droite. L’objet réel est à gauche ($x_{\mathrm{obj}} < 0$). Une image réelle se forme à droite ($x_{\mathrm{im}} > 0$) et une image virtuelle se trouve à gauche ($x_{\mathrm{im}} < 0$). La focale algébrique $f$ est positive pour une lentille convergente et négative pour une lentille divergente.

La **relation de conjugaison de Descartes** donne la position de l’image.

```math
\frac{1}{f} = \frac{1}{x_{\mathrm{im}}} - \frac{1}{x_{\mathrm{obj}}}
```

Le **grandissement transversal** $\gamma$ est le rapport des hauteurs algébriques de l’image et de l’objet.

```math
\gamma = \frac{h_{\mathrm{im}}}{h_{\mathrm{obj}}} = \frac{x_{\mathrm{im}}}{x_{\mathrm{obj}}}
```

Un grandissement négatif indique une image renversée. Sa valeur absolue indique le facteur de changement de taille. Dans le cas de la capture, $\gamma = 42 / (-42) = -1$. Pour une lentille convergente, lorsque l’objet est au foyer, les rayons émergents sont parallèles et l’image est à l’infini.

La construction GeoGebra permet de retrouver, à partir de la loi des lentilles minces, les relations utilisées pour représenter ce que voit l’œil à travers la lentille. [Fichier GeoGebra](geogebra_lentille.ggb)

## Choix techniques

- Le HTML, le CSS et le JavaScript tiennent dans un seul fichier, qui peut être servi directement par un hébergeur statique comme Netlify. Le simulateur fonctionne sans bibliothèque externe.
- Le **Canvas 2D** sert à tracer les rayons, à dessiner la scène et à afficher la vue à travers la lentille. Le JavaScript recalcule le tracé quand les paramètres ou les positions changent.
- Le flou sur l’écran est simulé par un **disque de confusion**. Son rayon dépend de l’ouverture de la lentille et de l’écart entre l’écran et le plan image. La vue à travers la lentille utilise l’angle des rayons qui atteignent l’œil.

## Licence et attribution

© 2026 Nelson Glardon. L’utilisation et l’adaptation sont autorisées dans un cadre pédagogique non commercial, avec attribution. [Licence](LICENSE.md) · [Notice d’attribution](NOTICE.md)
