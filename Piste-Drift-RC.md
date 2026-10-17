# Piste Drift RC — Guide illustré

Bienvenue sur le wiki de **Piste Drift RC**, le logiciel de conception de pistes de drift RC (échelle 1/10 par défaut).
Ce guide montre, étape par étape, comment dessiner une piste, l'habiller et l'exporter pour le club ou pour l'imprimante 3D.

![Exemple : une piste de 6 × 6 m dessinée avec le logiciel](https://github.com/user-attachments/assets/e98caf88-0b61-4d9b-a45c-9fad732f0ac5)

*Exemple réel : piste de 6 × 6 m, 4 tracés raccordés, vibreurs, barrières pleines, couloirs d'entrée et de sortie.*

---

## Sommaire

1. [Préparer l'espace](#1-préparer-lespace)
2. [Tracer la piste](#2-tracer-la-piste)
3. [Éditer le tracé](#3-éditer-le-tracé)
4. [Créer un niveau 2](#4-créer-un-niveau-2)
5. [Poser les barrières](#5-poser-les-barrières)
6. [Poser les vibreurs](#6-poser-les-vibreurs)
7. [Ajouter les marquages](#7-ajouter-les-marquages)
8. [Raccorder deux tracés](#8-raccorder-deux-tracés)
9. [Vue 3D](#9-vue-3d)
10. [Exporter : projet, PDF, maquette 3MF](#10-exporter--projet-pdf-maquette-3mf)
11. [Sur téléphone et tablette](#11-sur-téléphone-et-tablette)
12. [Raccourcis](#12-raccourcis)
13. [Questions fréquentes](#13-questions-fréquentes)
14. [À propos et crédits](#14-à-propos-et-crédits)

---

## 1. Préparer l'espace

Dans l'onglet **Piste** :

- **Espace disponible** : longueur et largeur de la salle ou de la zone, en mètres.
- **Voie** : largeur de la piste pour les nouveaux tracés (1,2 m par défaut), rayon minimal de virage et lissage.
- **Rayon des raccords** : arrondi automatique quand un tracé en rejoint un autre.
- **Sol autour de la piste** : couleur libre ou couleurs prêtes (Clair, Gazon, Béton, Moquette bleue, Parquet). Elle est visible en 2D et en 3D.
- **Maquette** : échelle (1/10 par défaut).

> 💡 La barre d'outils choisit le mode de travail, et **seuls les onglets utiles à l'outil choisi sont affichés**. Fichier et Aide restent toujours visibles.

---

## 2. Tracer la piste

Choisir **✏️ Tracer**, puis dessiner la piste d'un seul trait à la souris (ou au doigt).

![Tracé en cours](https://github.com/user-attachments/assets/06010076-0eeb-453b-b6b0-352a5c55bc30)

Au relâchement, le trait est recalculé en **lignes droites et belles courbes**.
En terminant près du point de départ, la piste se **boucle** automatiquement.

![Tracé lissé et bouclé](https://github.com/user-attachments/assets/ff75558a-4395-49d3-86a6-01568644853a)

- Commencer sur une **extrémité verte** prolonge un tracé existant.
- Terminer sur l'extrémité d'un autre tracé **raccorde** les deux.
- Les points **rouges** signalent un virage plus serré que le rayon minimal.

---

## 3. Éditer le tracé

Choisir **✋ Éditer** pour faire apparaître les points de contrôle.

![Mode Éditer](https://github.com/user-attachments/assets/55622235-965a-4650-8b8f-2890230df8af)

| Action | Comment |
|---|---|
| Déplacer un point | Le glisser. Seule la portion voisine est modifiée. |
| Ajouter un point | Cliquer sur la courbe |
| Supprimer un point | Clic droit, touche `Suppr` ou appui long sur téléphone |
| Changer la largeur d'un tracé | Régler la largeur dans l'onglet Piste, puis cliquer sur **Appliquer la largeur** (onglet Édition) |
| Relisser, boucler ou ouvrir | Boutons de l'onglet Édition |
| Supprimer une portion | Bouton **Gomme** (onglet Édition) |

---

## 4. Créer un niveau 2

Choisir **⛰️ Niveau**, puis glisser le long de la portion à surélever. Le pinceau suit la bonne branche, même à un croisement.

![Niveau 2](https://github.com/user-attachments/assets/006b0b36-48b4-4522-b607-b12606ba54c1)

Le logiciel calcule ensuite tout seul :
- les **rampes**, selon l'angle de pente choisi (onglet Niveaux) ;
- les **pieds**, jamais posés sur la piste du dessous ;
- la **hauteur libre** au croisement, avec une alerte en orange si elle est insuffisante.

Dans l'onglet Édition, **Niveau travaillé** n'affiche et ne modifie qu'un niveau à la fois. L'autre niveau est protégé et peut rester visible en transparence.

![Le pont du niveau 2 en 3D](https://github.com/user-attachments/assets/a152073c-83f2-4219-ab2b-1978602f5cfc)

---

## 5. Poser les barrières

Choisir **🚧 Barrières**, puis passer le pinceau le long du bord de la piste. Le **masque violet** indique où les barrières seront posées.

![Barrières au pinceau](https://github.com/user-attachments/assets/3b812af0-2843-4052-b91b-aef0b369c48c)

- Les barrières sont **pleines** et font 7,5 cm de haut (échelle 1/10).
- **Effacer** : clic droit maintenu, appui long ou option « Effacer » du pinceau.
- **Pré-remplir** : *extérieur des virages* ou *des deux côtés*, puis retoucher au pinceau.
- **Niveau 2 et rampes** : barrières **obligatoires des deux côtés**, posées automatiquement.
- Aucune barrière n'est posée sur un bord recouvert par une autre chaussée (épingle serrée, raccord).

---

## 6. Poser les vibreurs

Choisir **🟥 Vibreurs**, puis peindre le bord de la piste. Le **masque orange** montre la zone, et les vibreurs rouges et blancs se posent sur la piste, collés au bord.

![Vibreurs au pinceau](https://github.com/user-attachments/assets/3d9c9e46-3735-4e64-aabe-d5f11f811a61)

Réglages de l'onglet Vibreurs :

| Réglage | Par défaut |
|---|---|
| Largeur | 8 cm |
| Longueur d'une bande rouge ou blanche | 10 cm |
| Épaisseur côté bord (pente jusqu'à 1 mm vers l'intérieur) | 4 mm |
| Angle des extrémités (coupe en biais) | 30° |
| Longueur du biseau début et fin | 15 cm |

---

## 7. Ajouter les marquages

Choisir **◯ Marquage**, choisir le type de marquage dans l'onglet, puis cliquer sur la piste.

![Marquages](https://github.com/user-attachments/assets/96114219-db2d-4ac0-97cb-b72c3c61af79)

- **Point de passage** : numéroté automatiquement (P1, P2…).
- **Croix**.
- **Couloir d'entrée et couloir de sortie** : chaque entrée est **reliée à sa sortie** par une ligne blanche qui suit la courbe, côté intérieur ou extérieur selon l'endroit où ils sont posés.
- Glisser un marquage pour le déplacer. Le tourner avec `R` ou ⟲ ⟳, et le supprimer avec un clic droit ou `Suppr`.
- L'étiquette se modifie dans l'onglet.

---

## 8. Raccorder deux tracés

Quand le bout d'un tracé (rond vert) est posé sur la chaussée d'un autre tracé, le raccord est **arrondi automatiquement** des deux côtés. Les barrières et les vibreurs suivent l'arrondi.

![Raccord en T](https://github.com/user-attachments/assets/ee0fbe14-c2a5-4e0b-a0f3-fa12d4886d89)

Le rayon se règle dans l'onglet Piste (0 = pas d'arrondi).

---

## 9. Vue 3D

Le bouton **🧊 Vue 3D** affiche la piste en relief : tablier, rampes, pieds, barrières, vibreurs, marquages et couleur du sol.

![Vue 3D de la piste d'exemple](https://github.com/user-attachments/assets/677268d7-8482-4353-afa6-f5df590c72c6)

| Souris | Tactile |
|---|---|
| Glisser : tourner | Un doigt : tourner |
| Molette : zoom | Deux doigts : zoom |
| Clic droit : déplacer | — |

**Retour 2D** referme la vue 3D.

---

## 10. Exporter : projet, PDF, maquette 3MF

Tout se trouve dans l'onglet **Fichier**.

![Onglet Fichier](https://github.com/user-attachments/assets/5638bd5a-d148-4c5e-a883-9fe78881f035)

### Projet `.json`
- **Enregistrer** et **Ouvrir** un projet.
- Une sauvegarde automatique est faite dans le navigateur. La dernière piste revient à la réouverture.

### Dossier PDF (A4 ou A3 paysage, 4 pages)

| Page 1 : vue 2D cotée | Page 2 : vue 3D |
|---|---|
| ![PDF page 1](https://github.com/user-attachments/assets/646410a5-b698-43f4-a916-3cc5df4e66b5) | ![PDF page 2](https://github.com/user-attachments/assets/cd41a34d-44fe-4e34-a06a-500560650eaa) |

| Page 3 : quadrillage et repères | Page 4 : résumé |
|---|---|
| ![PDF page 3](https://github.com/user-attachments/assets/5d41c81c-617f-4af1-a7d7-14bb74e2955f) | ![PDF page 4](https://github.com/user-attachments/assets/17724261-9b17-463e-a3f8-3660b38b67ad) |

Les **repères numérotés** de la page 3, avec leurs coordonnées en page 4, servent à reporter la piste au sol avec un mètre.

### Maquette `.3mf` (Bambu Studio, PrusaSlicer…)
- Une seule pièce, **20 cm maximum** pour la plus grande dimension (la piste d'exemple de 6 × 6 m donne 191 × 200 mm, à l'échelle 1/31 environ).
- Épaisseur du socle réglable, barrières incluses ou non.
- Les pieds, barrières et épaisseurs gardent une taille minimale imprimable.
- Les vibreurs et marquages ne sont pas inclus dans la maquette.

---

## 11. Sur téléphone et tablette

L'application s'utilise aussi sur iPhone, iPad et Android : le menu est en haut, le plan en dessous.

| Menu ouvert | Menu replié |
|---|---|
| <img width="280" alt="Téléphone" src="https://github.com/user-attachments/assets/09a7b559-6392-490c-ae0b-0f606a7b8fb6" /> | <img width="280" alt="Menu replié" src="https://github.com/user-attachments/assets/b988cfa5-3343-46d5-8648-4a6bc6b94ff5" /> |

- **Un doigt** = la souris (tracer, glisser, peindre).
- **Deux doigts** = zoom et déplacement de la vue.
- **Appui long** = supprimer (point, marquage, vibreur, barrière).
- **☰ Menu** replie le panneau pour agrandir le plan.
- La barre d'outils et les onglets défilent horizontalement.

---

## 12. Raccourcis

| Touche | Action |
|---|---|
| `Ctrl+Z` | Annuler (jusqu'à 100 actions) |
| `Suppr` | Supprimer le point ou le marquage sélectionné |
| `1` / `2` | Passer le point sélectionné au niveau 1 ou 2 |
| `R` | Tourner le marquage sélectionné |
| Molette | Zoom |
| Bouton du milieu | Déplacer la vue |

---

## 13. Questions fréquentes

**La vue 3D ne s'affiche pas.**
Elle a besoin d'une connexion internet pour charger Three.js. Le reste de l'application fonctionne hors ligne.

**J'ai perdu ma piste.**
La dernière piste est restaurée automatiquement à l'ouverture, dans le même navigateur. Pour la garder à coup sûr, utiliser **Fichier → Enregistrer le projet**.

**Bambu Studio propose de réparer la maquette.**
Accepter la réparation : elle est sans conséquence sur la forme.

**Une barrière ou un vibreur manque dans un virage serré.**
C'est voulu : ils ne sont jamais posés sur un bord recouvert par la chaussée (épingle plus serrée que la demi-largeur de voie).

**Mon ancien projet a changé d'aspect.**
Les projets des anciennes versions sont convertis à l'ouverture. Par exemple, les anciennes glissières automatiques deviennent un masque de barrières modifiable au pinceau.

---

## 14. À propos et crédits

![À propos](https://github.com/user-attachments/assets/fc8acb71-f5c4-40bc-8369-0d617f7b131e)

- Idée, conception et essais : **Vince**
- Avec le club **RC DRIVERS 50**
- Vue 3D : [Three.js](https://threejs.org/)

Version décrite dans ce guide : **1.30.0**.


