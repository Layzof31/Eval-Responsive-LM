# Rapport d'Audit & Rescue Mobile - PeakClimb

* **Membre(s) du groupe :** Loïc Maître--Legrand
* **URL GitHub Pages :** https://layzof31.github.io/Eval-Responsive-LM/

---

## 1. Enquête : Défauts cachés identifiés

| # | Fichier concerné | Symptôme observé (DevTools / Lighthouse / Mobile) | Cause racine dans le code | Correction appliquée |
| :---: | :--- | :--- | :--- | :--- |
| 1 |index.html et tarifs.html | page ouverte sur mobile en version PC et on est obliger de zoomer avec les doigts pour lire | cause : <meta name="viewport" content="width=1024, user-scalable=no"> | correction : width=device-width, initial-scale=1, viewport-fit=cover |
| 2 |styles.css |Débordement et scroll horrizontal sur mobile  | cause :.page-shell  width: 1120px  | correction: .page-shell  width: min(100% - 2rem, 70rem) |
| 3 |styles.css | bouton coupé et grand blanc vide sous la navbar et la premiere image | cause : .hero-section height: 100vh; overflow: hidden |correction: .hero-section min-block-size: 100dvh |
| 4 |index.html et styles.css |boutons et lien du menu trop petit pour le pouces |cause : .icon-btn width: 22px; height: 22px |correction: min-block-size: 48px; min-inline-size: 48px et la navbar en bas sur mobile parce que c'est plus facile d'accées pour le pouce  |
| 5 |styles.css |horraires et tarifs des secteurs soont invisibles sur mobile |cause : .wall-hover-info opacity: 0 | correction : @media hover: hover; pointer: fine; et afficher tout le temps le tableau noir au lieu de cliquer sur chaque secteur pour le faire apparaitre  |
| 6 | index.html et styles.css| la carte bloc de la semaine est ecrasé et les mots sont coupés a droite |cause :  .wall-card  grid-template-columns: 200px 1fr |solution : .wall-slot container: wall / inline-size; @container wall inline-size >= 26rem  |
| 7 |index.html, tarifs.html et styles.css  | le tableau aperçu des formules d'accès déborde largement sur la droite  | cause : .pricing-table  width: 820px |corrections : entourer le tableau d'une <div class="table-wrapper en overflow-x: auto |
| 8 | | fond blanc qui éblouit la nuit  | |correction : rajouter un thème sombre  |
| 9 | | alerte lazy loading | | |
| 10 | | | | |

---

## 2. Preuves mesurées (Lighthouse Mobile & Smartphone réel)

* **Scores Lighthouse Mobile AVANT :** Performance `71` / Accessibilité `89` / Bonnes Pratiques `96`![capture lighthouse-avant](captures/lighthouse-avant.png)
* **Scores Lighthouse Mobile APRÈS (sur GitHub Pages) :** Performance `73` / Accessibilité `96` / Bonnes Pratiques `96` ![capture lighthouse-apres](captures/lighthouse-apres.png)
* **Test sur smartphone réel :** Samsung s21 fe + Android + Chrome + site lisible sans zoom, plus de debordement a droite sur le tableau et menu acczssible en bas 

---

## 3. Deux arbitrages techniques justifiés (2 à 4 lignes chacun)

### Arbitrage 1 - Ergonomie mobile (navigation, tableau des tarifs ou formulaire)
*Sur mobile, j'ai placé le menu en bas avec `env(safe-area-inset-bottom)` pour cliquer facilement au pouce, puis il repasse en haut dès 768px. Pour les tarifs, j'ai gardé un tableau scrollable (`overflow-x: auto`) plutôt que des cartes afin de comparer facilement les prix.*

### Arbitrage 2 - Performance ou CSS avancé (images/CLS, `@container`, mode sombre ou PWA)
*J'ai utilisé `@container` sur les cartes des secteurs pour qu'elles s'adaptent toutes seules à la largeur de leur colonne sans créer deux classes CSS. J'ai aussi affiché les horaires en permanence sur mobile*
