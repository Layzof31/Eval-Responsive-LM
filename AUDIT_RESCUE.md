# Rapport d'Audit & Rescue Mobile - PeakClimb

* **Membre(s) du groupe :** Loïc Maître--Legrand
* **URL GitHub Pages :** https://layzof31.github.io/Eval-Responsive-LM/

---

## 1. Enquête : Défauts cachés identifiés

| # | Fichier concerné | Symptôme observé (DevTools / Lighthouse / Mobile) | Cause racine dans le code | Correction appliquée |
| :---: | :--- | :--- | :--- | :--- |
| 1 |index.html et tarifs.html | page ouverte sur mobile en version PC et on est obliger de zoomer avec les doigts pour lire |cause : <meta name="viewport" content="width=1024, user-scalable=no"> |correction : width=device-width, initial-scale=1, viewport-fit=cover |
| 2 |styles.css |Débordement et scroll horrizontal sur mobile  | cause :.page-shell  width: 1120px  | correction: .page-shell  width: min(100% - 2rem, 70rem) |
| 3 |styles.css | bouton coupé et grand blanc vide sous la navbar et la premiere image | cause : .hero-section height: 100vh; overflow: hidden |correction: .hero-section min-block-size: 100dvh |
| 4 |index.html et styles.css |boutons et lien du menu trop petit pour le pouces |cause : .icon-btn width: 22px; height: 22px |correction: min-block-size: 48px; min-inline-size: 48px et la navbar en bas sur mobile parce que c'est plus facile d'accées pour le pouce  |
| 5 | | | | |
| 6 | | | | |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |

---

## 2. Preuves mesurées (Lighthouse Mobile & Smartphone réel)

* **Scores Lighthouse Mobile AVANT :** Performance `71` / Accessibilité `89` / Bonnes Pratiques `96`![capture lighthouse-avant](captures/lighthouse-avant.png)
* **Scores Lighthouse Mobile APRÈS (sur GitHub Pages) :** Performance `...` / Accessibilité `...` / Bonnes Pratiques `...` *(joindre capture si possible)*
* **Test sur smartphone réel :** modèle + OS + navigateur + constat après déploiement

---

## 3. Deux arbitrages techniques justifiés (2 à 4 lignes chacun)

### Arbitrage 1 - Ergonomie mobile (navigation, tableau des tarifs ou formulaire)
*(Expliquez votre choix et pourquoi il fonctionne mieux sur smartphone que les autres options)*

### Arbitrage 2 - Performance ou CSS avancé (images/CLS, `@container`, mode sombre ou PWA)
*(Expliquez votre choix technique et l'impact concret mesuré)*
