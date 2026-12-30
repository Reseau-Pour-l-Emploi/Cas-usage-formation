# Parcours Formation | Tableau de bord RPE

Parcours guidé dans les données du tableau de bord du Réseau pour l'emploi : **« Envoyons-nous les bonnes personnes dans les bonnes formations (dispositif et métier) ? »**

Page principale : un **diagnostic en quatre étapes** rédigé dès le choix du territoire (résultats, origine de l'écart, où agir : ce qui s'impose puis ce que nous décidons dans l'ordre du parcours, pistes d'action), le détail s'ouvrant en fenêtre ; la **comparaison des territoires** d'un département ou d'une région, puis la préparation de l'action (fiche « Pistes de réflexion », plan, territoires proches dont s'inspirer, récapitulatif exportable). La version précédente, parcours guidé en trois étapes (Situer, Comprendre, Agir), reste disponible dans `v1/`. Méthode exploratoire : une approche parmi d'autres, à compléter avec les partenaires.

> Les données livrées dans `data/` sont **fictives** (14 CLPE inventés). Elles servent de modèle de format.

## Contenu du dépôt

```
index.html               version 2, page principale (autonome : polices, logos, bibliothèques PDF intégrés, aucun CDN)
v1/index.html            version 1, parcours guidé en trois étapes (lit ../data/)
modele-donnees.html      dessin d'enregistrement des fichiers de données
data/
  meta.json              version, date de mise à jour, période, bandeau ; v2 : lien_fiches_action, tdb_rpe (liens vers le TdB RPE), appui (encadré « demander un appui »)
  ref/                   référentiels : territoires, territoires proches, métiers, problématiques, pistes (familles), évaluations nationales,
                         liens vers les pages du TdB RPE (liens_tdb.csv), repères d'impact et de coût (reperes_dispositifs.csv),
                         tensions Dares 2025 (tensions_dares.csv) et passage ROME vers FAP (passage_rome_fap.csv)
  faits/                 comptages par CLPE : sortants, publics, inscrits, métiers, offres, demande, problématiques,
                         sortants par organisme de formation avec abandons (sortants_organisme.csv, v2)
scripts/
  controle.py            contrôles avant publication (Python 3, bibliothèque standard)
.nojekyll                publication telle quelle par GitHub Pages
```

## Deux versions

| Page | Contenu |
|---|---|
| `index.html` | Version 2, page principale : **diagnostic en logigramme**, plié à l'ouverture, avec une barre des étapes toujours visible. En tête, l'**hypothèse principale** (part de l'écart la plus lourde, ce qui l'appuie, ce qui reste à vérifier avec les partenaires). 1. Résultats : trois critères et l'écart qui reste ; rang parmi les territoires proches et dans la région, dynamique sur 6 mois, courbe sur 12 mois glissants et comparaison public par public avec le territoire le plus proche. 2. Origine de l'écart : dispositifs, publics, conjoncture locale, écart qui reste. 3. **Arbre des questions** : A. ce qui s'impose (publics inscrits, marché local, conjoncture) ; B. ce que nous décidons, dans l'ordre du parcours (orienter, choisir la formation, faire réussir le parcours, réussir la sortie), chaque question avec ce qu'on regarde, ce à quoi on compare, les pages du TdB RPE où la retrouver et les questions sans donnée (remplissage des sessions, coût) ; les six thèmes s'y rangent, « Analyse et pistes » ouvre le thème dans une fenêtre (constats, sens, question à se poser ensemble, tableaux dont abandons et résultats par organisme, pistes réglables). 4. Pistes par famille (orientation, choix, parcours, sortie) et par nature (volume, ciblage, qualité), points forts à consolider, vigilance. Points de vigilance sur les données ; repères de lecture en bas de page, dont « le sens de l'indicateur ». Page « Territoires » : un CLPE par ligne pour un département, une région ou l'ensemble, et vue en groupes selon l'origine de l'écart. Page « Préparer l'action » : fiche « Pistes de réflexion » exportable en PDF (une page), plan d'action, territoires proches, vos pistes, récapitulatif. Page « Repères nationaux » : impact et coût par dispositif, évaluations |
| `v1/index.html` | Version 1 : parcours guidé Situer, Comprendre, Agir |

Les deux versions lisent le même dossier `data/`. Adresse de la version 1 : `.../v1/index.html#situer/CLPE00006`.

## Publier sur GitHub Pages

1. Déposer l'ensemble des fichiers à la racine du nouveau dépôt, y compris le fichier caché `.nojekyll`.
2. *Settings > Pages* : source « Deploy from a branch », branche principale, dossier `/ (root)`.
3. La page lit les fichiers de `data/` à chaque ouverture (sans cache).

## Adresse d'un territoire

L'étape et le territoire consultés figurent dans l'adresse, à partager ou à mettre en favori :

| Territoire | Exemple d'adresse |
|---|---|
| CLPE | `.../index.html#situer/CLPE00006` |
| Département | `.../index.html#action/DEP-D01` |
| Région | `.../index.html#reperes/REG-R01` |

Pages de la version 2 : `situer` (diagnostic), `territoires` (comparer les territoires), `action` (préparer l'action), `reperes` (repères nationaux), `methode`. Version 1 : `.../v1/index.html` avec les étapes `situer`, `comprendre`, `agir`, `methode`. Un département ou une région additionne les comptages de ses CLPE ; il est comparé aux autres départements de sa région, ou aux autres régions (modifiable dans `ref/proches.csv`). Un code inconnu ouvre le dernier territoire consulté.

## Mettre à jour les données

**Actualisation mensuelle, sur 12 mois glissants.** Chaque source garde son propre dernier mois disponible (exemple en novembre 2026) :

| Source | Nature | Dernier mois | 12 mois retenus |
|---|---|---|---|
| Demandeurs d'emploi inscrits | stock | septembre 2026 | octobre 2025 à septembre 2026 |
| Offres d'emploi | flux | juillet 2026 | août 2025 à juillet 2026 |
| Entrées en formation | flux | juin 2026 | juillet 2025 à juin 2026 |
| Sortants de formation, accès à l'emploi à 6 mois | flux | cohorte de février 2026 | mars 2025 à février 2026 |

Ces périodes sont déclarées dans `data/meta.json` (rubrique `periodes`) : la page les affiche avec les limites d'interprétation (périodes décalées, stock et flux), et le script de contrôle vérifie qu'elles correspondent aux données.


1. Extraire les comptages du tableau de bord RPE au format décrit dans `modele-donnees.html` (CSV, séparateur `;`, UTF-8, comptages et jamais de taux).
2. Contrôler : `python3 scripts/controle.py data --seuil 5` (code retour 1 en cas d'erreur bloquante ; `--seuil` signale les effectifs sous le seuil de secret statistique).
3. Mettre à jour `data/meta.json` : `date_mise_a_jour`, `periode_12_mois`, les `periodes` de chaque source, et `donnees` à `reelles` avec un `badge` vide pour retirer la mention de maquette.
4. Commit sur la branche principale : GitHub Pages republie.

Aucune modification de `index.html` n'est nécessaire pour changer les territoires, les territoires proches, les métiers, les problématiques ou les textes et paramètres des pistes (`ref/leviers.csv`).

## Liens vers le TdB RPE, appui

- `data/ref/liens_tdb.csv` : une ligne par page du TdB RPE citée (code, thème, libellé, identifiant de page DigDash relevé le 30/12/2026, niveau du filtre territoire, filtres ajoutés, réglage à faire à la main, aide à la lecture). Les questions de l'arbre et les fenêtres des thèmes y renvoient : chaque lien ouvre la page filtrée et indique comment analyser le résultat.
- `data/ref/territoires.csv`, colonnes `code_tdb_clpe`, `code_tdb_departement`, `code_tdb_region` : codes territoire du TdB RPE. **Les codes fournis sont des codes de démonstration** : les remplacer par ceux des vrais territoires.
- `data/meta.json`, rubrique `tdb_rpe` : `url` de la page du tableau de bord (sans paramètres d'accès) ; `filtre_territoire` à `true` pour ouvrir chaque page filtrée sur le territoire. Les bascules d'affichage (Accès / Présence, Cumul / Mensuel) ne se règlent pas par l'adresse : le « réglage » de chaque lien le rappelle. Si une page s'ouvre sur l'écran de connexion, ouvrir d'abord le TdB RPE une fois dans le navigateur.
- `data/meta.json`, rubrique `appui` : titre, texte, contact et lien (`https:` ou `mailto:`) de l'encadré « Pour aller plus loin : demander un appui » ; texte vide pour le masquer.
- `data/ref/reperes_dispositifs.csv` : impact et coût par dispositif (ordres de grandeur nationaux, source obligatoire), affichés dans « Repères nationaux ».
- `data/faits/sortants_organisme.csv` : sortants, abandons et accès à l'emploi par organisme de formation et domaine (tableau personnalisé des sortants du TdB RPE). Sans ce fichier, les constats « abandons » et « résultats par organisme » n'apparaissent pas.
- `data/faits/inscrits_public.csv`, colonne `nb_entres_formation_6m` : inscrits entrés en formation dans les 6 mois (moyenne des 12 fins de mois). Sert au taux d'accès à la formation par public ; mesure de référence à terme : cohortes d'inscrits (Dares Focus n° 60).
- `data/ref/tensions_dares.csv` et `data/ref/passage_rome_fap.csv` : tensions 2025 de la Dares (Dares Résultats n° 46) et rattachement des métiers ROME aux familles professionnelles. Ajouter les lignes du département (fichier « FAP 228 x DEP ») pour lire la tension au bon niveau ; sans ces fichiers, le constat « métiers en tension (Dares) » n'apparaît pas.

## Évaluations nationales

`data/ref/evaluations.csv` (une ligne par étude), `data/ref/evaluations_resultats.csv` (une ligne par résultat) et `data/ref/evaluations_definitions.csv` (définitions des termes employés) alimentent le bloc « Ce que disent les évaluations nationales » de l'étape Agir. Chaque résultat est rattaché à des pistes (`L1` à `L12`), à des questions (`q1` à `q3`) et à des métiers (codes ROME). Exemple fourni : Dares, Rapport d'études n° 63, janvier 2025. Les sources sont numérotées et renvoyées en note en bas du bloc. Ces fichiers sont facultatifs : sans eux, le bloc n'apparaît pas.

Le champ et les limites de chaque étude sont obligatoires : ces résultats nationaux ne tiennent pas compte du contexte propre à chaque territoire, et la page le rappelle à côté de chacun d'eux.

## Points d'attention

- **Ouverture en local** (double-clic sur `index.html`) : le navigateur bloque la lecture des fichiers `data/`. La page affiche alors les **données de démonstration intégrées** (copie des CSV fictifs) et l'indique en pied de page. Les fichiers de `data/` ne sont lus qu'une fois la page publiée.
- Même message en pied de page si un fichier de `data/` est absent ou illisible sur GitHub Pages : vérifier le nom et l'emplacement des fichiers.
- **Pistes ajoutées** par l'utilisateur : conservées le temps de la session du navigateur (onglet), jamais envoyées ni stockées sur le dépôt.
- **Exports** (PDF, CSV, copie) : générés dans le navigateur.
- Données : uniquement des agrégats par CLPE, aucune donnée individuelle. Appliquer le secret statistique avant publication, le dépôt pouvant être public.
