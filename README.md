# 💊 Pharmacies des États-Unis · Toutes les pharmacies américaines sur une seule application

**102 417 pharmacies en activité, 12 221 villes, 3 228 comtés, 50 États, le district fédéral et 5 territoires : tout le réseau officinal des États-Unis, pharmacie par pharmacie.**
Une application interactive qui réunit l'annuaire complet des pharmacies américaines, leurs adresses et leurs téléphones, leur position exacte sur la carte, les enseignes et les groupes qui les exploitent, et toutes les statistiques par État, par comté et par ville.

👉 **Ouvrir l'application : https://abdoulhamiddiallo.github.io/pharmacies-etats-unis/**

---

## 🖥️ Aperçu de l'application

![Accueil de l'application](apercu.png)

| Le tableau de bord | La carte des pharmacies (Manhattan) |
|---|---|
| ![Tableau de bord national](captures/tableau.jpg) | ![Pharmacies de Manhattan placées à leur adresse](captures/carte.jpg) |

| Les 50 États | La fiche d'une ville |
|---|---|
| ![Carte, dix premiers et tableau complet des États](captures/etats.jpg) | ![Fiche de la ville de New York](captures/ville.jpg) |

| Accès et proximité | Les entreprises du marché |
|---|---|
| ![Score d'accès des États](captures/acces.jpg) | ![Groupes, PBM et grossistes](captures/entreprises.jpg) |

| Format téléphone, accueil | Format téléphone, tableau de bord |
|---|---|
| <img src="captures/telephone.jpg" alt="Accueil sur téléphone" width="300"> | <img src="captures/telephone-tableau.jpg" alt="Tableau de bord sur téléphone" width="300"> |

---

## 📊 Résultats clés

| Indicateur | Valeur |
|---|---|
| Pharmacies en activité | **102 417** |
| Habitants pour une pharmacie | **3 371**, soit 29,7 pharmacies pour 100 000 habitants |
| Pharmacies indépendantes | **51 718**, soit 50,5 % du réseau |
| Pharmacies de chaînes et de réseaux | **40 937** points de vente, 46 enseignes suivies |
| Hôpitaux, santé et secteur public | **7 830** |
| Pharmacies placées à leur adresse exacte | **93 831**, soit 91,6 % |
| Distance médiane jusqu'à la pharmacie voisine | **365 m** |
| Pharmacies à plus de 5 km de toute autre | **3 643** |
| Comtés sans aucune pharmacie | **122**, où vivent 390 087 habitants |
| État le plus dense | **Virginie-Occidentale**, 46,7 pour 100 000 habitants |
| État le moins dense | **New Hampshire**, 20,1 pour 100 000 habitants |
| Ville la mieux pourvue | **Brooklyn**, 1 544 pharmacies |
| Pharmacies inscrites depuis 2016 | **30 250** |

---

## 💼 Ce que l'application met en lumière

- **Trouver une pharmacie en quelques secondes** : par nom, adresse, ville, code postal ou numéro NPI, sur la carte ou dans l'annuaire, avec le téléphone et l'itinéraire.
- **Mesurer l'accès aux soins** : un score d'accès sur 100 pour chaque État, la population des comtés sans pharmacie, les distances d'adresse à adresse.
- **Comprendre qui tient le marché** : les chaînes contre les indépendants État par État, les 46 enseignes, les grands groupes, les gestionnaires de remboursement et les grossistes.
- **Comparer les territoires** : 50 États, 9 divisions, 3 228 comtés et 12 221 villes, chacun avec sa fiche, ses classements et ses graphiques.
- **Lire le registre avec un œil critique** : l'écart entre le nombre de pharmacies inscrites et le nombre de magasins déclarés par les enseignes, et un signalement des fiches anciennes.

---

## 🧭 Synthèse

L'application est organisée en sept parties :

**Trouver**
- **Carte des pharmacies** : fond de carte réel, satellite, vue en 3D, carte de chaleur, couleurs par enseigne, favoris, export CSV, liste des pharmacies de la zone affichée.
- **L'Amérique s'allume** : chaque pharmacie s'allume l'année de son inscription, de 2005 à 2026.
- **Annuaire complet**, **Villes et localités** (une fiche par ville) et **Autour de moi**.

**Les cartes**
- **Carte des indicateurs** et **Les comtés** : densité, habitants par pharmacie, indépendants, déserts pharmaceutiques.

**Les États**
- **Les 55 États et territoires**, chacun avec sa fiche, **Classements**, **Comparateur**, **Les grandes régions** et **Population et pharmacies**.

**Les acteurs**
- **Les entreprises du marché**, **Les enseignes**, **Indépendants contre chaînes** et **Types de pharmacies**.

**Les chiffres**
- **Tableau de bord** : tous les graphiques à l'échelle du pays ou d'un État au choix.
- **Accès et proximité**, **Ouvertures et ancienneté**, **Records**, **Les noms** et **Les États-Unis et le monde**.

**Jouer**
- **Quiz**.

**Sources et méthode**

---

## 🔄 Chaîne de traitement des données

1. **Collecte** : extraction intégrale du registre fédéral NPPES (Centers for Medicare & Medicaid Services), code postal par code postal, de toutes les fiches actives de la famille des pharmacies.
2. **Classement** : chaque fiche est rattachée à son enseigne et à son groupe à partir de sa raison sociale, de son nom commercial et de sa maison mère, puis classée en chaîne, indépendant, établissement de santé ou personne physique.
3. **Géolocalisation** : chaque adresse est envoyée au service officiel de géocodage du Bureau du recensement (Census Geocoder, référentiel TIGER), en deux passages ; les adresses non reconnues sont placées au centre de leur code postal.
4. **Rattachement** : chaque pharmacie est reliée à son comté, puis aux populations 2025 du Bureau du recensement.
5. **Calculs** : densités, habitants par pharmacie, distance à la pharmacie voisine, distance du centre de chaque comté à la pharmacie la plus proche, score d'accès, concentration par ville.
6. **Restitution** : cartes, graphiques, fiches, classements, comparateur et quiz.

---

## 🧬 Traçabilité des chiffres

| Donnée affichée | Calcul | Source |
|---|---|---|
| Nom, adresse, téléphone, spécialité, date d'inscription | fiche active de la pharmacie | Registre NPPES, CMS |
| Position sur la carte | géocodage de l'adresse | Census Geocoder, Bureau du recensement |
| Populations des États et des comtés | estimations 2025 | Bureau du recensement |
| Densité | pharmacies ÷ population × 100 000 | Calcul de l'application |
| Distance à la pharmacie voisine | vol d'oiseau, d'adresse à adresse | Calcul de l'application |
| Score d'accès | densité 40 %, population couverte 25 %, comtés équipés 15 %, distance 20 % | Calcul de l'application |
| Ventes, PBM et grossistes | parts de marché 2025 | Drug Channels Institute, Morningstar |
| Magasins déclarés par les enseignes | communications des entreprises | CVS Health, Walgreens, Chain Drug Review |

---

## 🏗️ Architecture

- **Une seule page HTML autonome** : données compressées, styles, scripts, cartes et graphiques réunis dans `index.html`, sans serveur ni base de données.
- **Navigation par rubriques** avec barre latérale, recherche générale (Ctrl+K) sur les pharmacies, les villes et les États.
- **Carte vectorielle** avec fond de carte réel, satellite, 3D et carte de chaleur ; cartes des États et des comtés dessinées à partir des contours officiels.
- **Graphiques en SVG dessinés à la main** : courbes, nuages de bulles, courbe de concentration, mosaïque des États, histogrammes, anneaux, podiums.
- **Thème jour et nuit**, mémorisé dans le navigateur.
- **Format téléphone soigné** : menu escamotable, graphiques redessinés pour l'écran étroit, tableaux défilants.

---

## 🛠️ Technologies

- HTML5, CSS3 (grilles, variables de thème, `color-mix`), JavaScript
- D3.js et TopoJSON pour les cartes et les graphiques, MapLibre GL pour la carte des pharmacies
- Polices Google : Inter, Sora, Barlow Condensed, JetBrains Mono
- GitHub Pages pour la mise en ligne

---

## ✅ Conclusion

Les États-Unis comptent une pharmacie pour 3 371 habitants, mais ce chiffre cache des écarts considérables : de 46,7 pharmacies pour 100 000 habitants en Virginie-Occidentale à 20,1 dans le New Hampshire, des grandes villes où la voisine est à quelques dizaines de mètres, et 122 comtés sans aucune pharmacie. L'application met toutes ces pharmacies sur la même carte et dans les mêmes tableaux, pour que chacun puisse en trouver une, comparer des territoires et comprendre qui tient le réseau.

---

## 💡 Le mot de la fin

Construire pour explorer. Explorer pour comprendre. Et apprendre en chemin.

**Abdoul Hamid Diallo** · Microsoft Fabric Data Engineer
[LinkedIn](https://www.linkedin.com/in/abdoul-hamid-diallo-fabric-data-engineer/) · [Toutes mes applications](https://abdoulhamiddiallo.github.io/)
