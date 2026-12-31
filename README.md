# Cas d'usage formation RPE | Tableau de bord RPE

Parcours guidé dans les données du tableau de bord du Réseau pour l'emploi : **« Envoyons-nous les bonnes personnes dans les bonnes formations (dispositif et métier) ? »**

Page principale : un **diagnostic en quatre étapes** rédigé dès le choix du territoire (résultats, origine de l'écart, où agir : ce qui s'impose puis ce que nous décidons dans l'ordre du parcours, pistes d'action), le détail s'ouvrant en fenêtre ; la **comparaison des territoires** d'un département ou d'une région, puis la préparation de l'action (fiche « Pistes de réflexion », plan, territoires proches dont s'inspirer, récapitulatif exportable). Méthode exploratoire : une approche parmi d'autres, à compléter avec les partenaires.

> Les données livrées dans `data/` sont **fictives** (14 CLPE inventés). Elles servent de modèle de format.

## Contenu du dépôt

```
index.html               page principale (autonome : polices, logos, bibliothèques PDF intégrés, aucun CDN)
modele-donnees.html      dessin d'enregistrement des fichiers de données
data/
  meta.json              version, date de mise à jour, période, bandeau, lien_fiches_action, tdb_rpe (liens vers le TdB RPE), appui (encadré « demander un appui »)
  ref/                   référentiels : territoires, territoires proches, métiers, problématiques, pistes (familles), évaluations nationales,
                         liens vers les pages du TdB RPE (liens_tdb.csv), repères d'impact et de coût (reperes_dispositifs.csv),
                         tensions Dares 2025 (tensions_dares.csv) et passage ROME vers FAP (passage_rome_fap.csv)
  faits/                 comptages par CLPE : sortants, publics, inscrits, métiers, offres, demande, problématiques,
                         sortants par organisme de formation avec abandons (sortants_organisme.csv)
production/
  gabarits/              en-têtes des fichiers à produire chaque trimestre, modèle de meta.json
  referentiel/           territoires.csv : les 363 CLPE avec les codes du TdB RPE
scripts/
  controle.py            contrôles avant publication (Python 3, bibliothèque standard)
.nojekyll                publication telle quelle par GitHub Pages
```

## La page

| Page | Contenu |
|---|---|
| `index.html` | Page principale : **diagnostic en 4 étapes**, lues une à une par la barre des étapes ; le détail s'ouvre en fenêtre. En tête, le titre du diagnostic, les thèmes à regarder en premier et l'**hypothèse principale**. 1. Résultats : trois critères, l'écart qui reste et le rang. 2. Origine de l'écart : dispositifs, publics, conjoncture locale, écart qui reste. 3. Où agir : A. ce qui s'impose (publics inscrits, marché local, conjoncture, moyens de formation) ; B. ce que nous décidons, de l'orientation à la sortie ; chaque thème s'ouvre sur ses constats, avec un volet pour les tests, les graphiques et tableaux et les pistes d'action. 4. Pistes d'action, rangées par étape du parcours. Pages « Territoires », « Préparer l'action » (plan et fiche PDF), « Repères nationaux » et « Méthode ». |

La page lit le dossier `data/`.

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

Pages : `situer` (diagnostic), `territoires` (comparer les territoires), `action` (préparer l'action), `reperes` (repères nationaux), `methode`. Un département ou une région additionne les comptages de ses CLPE ; il est comparé aux autres départements de sa région, ou aux autres régions (modifiable dans `ref/proches.csv`). Un code inconnu ouvre le dernier territoire consulté.

## Mettre à jour les données

**Production trimestrielle (janvier, avril, juillet, octobre), sur 12 mois glissants.** Entre deux productions, les utilisateurs suivent les indicateurs chaque mois dans le TdB RPE, vers lequel la page renvoie à chaque question. La liste des fichiers à produire, leur grain et l'historique attendu (25 mois au moins pour `sortants_mois` : 24 mesurés à 6 mois et 1 à 3 récents ; 24 mois par série pour `demande_offres_mois`, 12 mois cumulés pour les autres) sont décrits dans `modele-donnees.html`, rubrique « Production trimestrielle » ; les en-têtes exacts sont dans `production/gabarits/`.

Chaque source garde son propre dernier mois disponible (exemple des données fournies, novembre 2026) :

| Source | Nature | Dernier mois | 12 mois retenus |
|---|---|---|---|
| Demandeurs d'emploi inscrits | stock | septembre 2026 | octobre 2025 à septembre 2026 |
| Offres d'emploi | flux | juillet 2026 | août 2025 à juillet 2026 |
| Entrées en formation | flux | juin 2026 | juillet 2025 à juin 2026 |
| Sortants de formation, accès à l'emploi à 6 mois | flux | cohorte de février 2026 | mars 2025 à février 2026 |

Ces périodes sont déclarées dans `data/meta.json` (rubrique `periodes`) : la page les affiche avec les limites d'interprétation (périodes décalées, stock et flux), et le script de contrôle vérifie qu'elles correspondent aux données.


1. Produire les comptages par CLPE au format décrit dans `modele-donnees.html` (CSV, séparateur `;`, UTF-8, comptages et jamais de taux), à partir des gabarits de `production/gabarits/`.
2. Contrôler : `python3 scripts/controle.py data --seuil 5` (code retour 1 en cas d'erreur bloquante ; `--seuil` signale les effectifs sous le seuil de secret statistique).
3. Mettre à jour `data/meta.json` (modèle : `production/gabarits/meta.json`) : `date_mise_a_jour`, `periode_12_mois`, les `periodes` de chaque source, et `donnees` à `reelles` avec un `badge` vide pour retirer la mention de maquette.
4. Commit sur la branche principale : GitHub Pages republie.

Aucune modification de `index.html` n'est nécessaire pour changer les territoires, les territoires proches, les métiers, les problématiques ou les textes et paramètres des pistes (`ref/leviers.csv`).

## Liens vers le TdB RPE, appui

- `data/ref/liens_tdb.csv` : une ligne par page du TdB RPE citée (code, thème, libellé, identifiant de page DigDash relevé le 30/12/2026, niveau du filtre territoire, filtres ajoutés, réglage à faire à la main, aide à la lecture). Les questions de l'arbre et les fenêtres des thèmes y renvoient : chaque lien ouvre la page filtrée et indique comment analyser le résultat.
- `data/ref/territoires.csv`, colonnes `code_tdb_clpe`, `code_tdb_departement`, `code_tdb_region` : codes territoire du TdB RPE. Les données de démonstration rattachent les CLPE fictifs à de vrais codes du TdB RPE. Le référentiel réel des 363 CLPE, avec les codes du TdB RPE (relevé du 28/12/2026, contrôlé le 30/12/2026), est fourni dans `production/referentiel/territoires.csv` : à copier dans `data/ref/territoires.csv` à la première production.
- `data/meta.json`, rubrique `tdb_rpe` : `url` de la page du tableau de bord (sans paramètres d'accès) ; `filtre_territoire` à `true` pour ouvrir chaque page filtrée sur le territoire. Les bascules d'affichage (Accès / Présence, Cumul / Mensuel) ne se règlent pas par l'adresse : le « réglage » de chaque lien le rappelle. Si une page s'ouvre sur l'écran de connexion, ouvrir d'abord le TdB RPE une fois dans le navigateur.
- `data/meta.json`, rubrique `appui` : titre, texte, contact et lien (`https:` ou `mailto:`) de l'encadré « Pour aller plus loin : demander un appui » ; texte vide pour le masquer.
- `data/ref/reperes_dispositifs.csv` : impact et coût par dispositif (ordres de grandeur nationaux, source obligatoire), affichés dans « Repères nationaux ».
- `data/ref/publications.csv` : publications de référence (ce qu'on en retient, thèmes concernés, lien BNSP), affichées dans « Repères nationaux ».
- `data/ref/reperes_themes.csv` : repères nationaux et notes de vigilance par thème (renvoient aux codes de `publications.csv`), affichés en bas des graphiques et tableaux de chaque thème.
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
