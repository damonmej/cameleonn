# 🦎 Description Produit Caméléon

> Nuit de l'Info 2026 · Défi Decathlon · Thème « Développement et sport »

Une sous-page « description de produit » qui **change de peau selon l'article** : une paire de chaussettes de tennis et un vélo Gravel Van Rysel n'ont plus le même moule. Le ton, la mise en page, les couleurs, les fonctionnalités et le niveau de détail s'adaptent au produit **et** au niveau de l'utilisateur.

**Démo :** https://claude.ai/artifact/6LRbuWuTp65jceJ2eotDTj
**Fichier unique :** `decathlon-cameleon.html` (HTML + CSS + JS, aucun build, aucune dépendance à installer)

---

## Le concept

Un seul moteur de rendu, deux personnalités :

| | Chaussettes Artengo RS 100 | Vélo Gravel Van Rysel |
|---|---|---|
| **Ambiance** | Clair, arrondi, doux | Sombre « atelier », anguleux, titres condensés |
| **Illustration** | Chaussette avec les 3 zones de bouclette | Cadre dessiné en SVG, recalculé selon la taille |
| **Choix** | Lots de 1 à 3 (3 à 9 paires), couleur, pointure | Taille de cadre, créneaux de montage à l'atelier |
| **Données clés** | Composition, résistance, entretien, impact CO₂e | Reach, stack, empattement, composants |

Le passage d'un produit à l'autre déclenche une transition de type *morph* (View Transitions API, désactivée si l'utilisateur préfère moins de mouvement).

---

## Niveaux de réalisation

### ✅ Niveau 1 : Interface à géométrie variable
- Mise en page, palette, typographies et rayon des angles pilotés par des variables CSS qui changent selon le produit.
- Chaussettes : choix du lot, couleur, pointure, zones de résistance.
- Vélo : géométrie par taille (le schéma SVG se redessine), composants, disponibilité atelier.

### ✅ Niveau 2 : Créativité UX et écosystème sportif
- **Guide des tailles intelligent** : saisis ta pointure ou ta taille en cm, la taille conseillée est proposée et applicable en un clic.
- **Mise en situation terrain** : 3 scénarios par produit (match en club, bikepacking, trajet quotidien...) avec un conseil concret.
- **Recommandation contextuelle d'accessoires** : elle change avec le scénario choisi.
- **Seconde vie et réparabilité** : garantie, entretien, raccommodage, reprise, pièces remplaçables.

### ✅ Niveau 3 : Accessibilité augmentée et inclusivité
- Balises sémantiques (`header`, `main`, `nav`, `section`, `table` avec `caption` et `th scope`), un seul `h1`, lien d'évitement.
- Navigation 100 % clavier, focus visible, cibles tactiles d'au moins 44 px, états exposés avec `aria-pressed`.
- Annonces vocales des actions via une zone `aria-live`.
- Modes adaptatifs :
  - **Lecture épurée** (anti-surcharge cognitive) : masque illustrations et sections secondaires, resserre la colonne, supprime les animations.
  - **Texte +** : agrandit la typographie de toute la page.
  - **Contraste** : thème noir et jaune à fort contraste.
  - **Écouter** : synthèse audio du produit (Web Speech API, voix française).
- Respect de `prefers-reduced-motion`.

### ✅ Niveau 4 : Personnalisation et IA contextuelle
- **Sélecteur de niveau** (*Je débute / Je pratique / Expert*) : l'accroche, les bénéfices et les lignes de la fiche technique sont réécrits. Le débutant lit des bénéfices concrets, l'expert lit composition, cotes de géométrie, tests et CO₂e.
- **Tri intelligent des avis** : ils sont classés selon la proximité avec le niveau choisi, avec un badge « Proche de toi ».
- **Réécriture par LLM** : le bouton « Adapter pour moi » envoie à Claude la fiche produit, le niveau et un contexte libre (« je prépare mon premier tournoi »). Le prompt interdit d'inventer une caractéristique absente de la fiche. L'IA va donc plus loin qu'un chatbot : elle transforme le contenu de la page.
- **Repli sans IA** : si l'IA est indisponible, la version adaptée sans LLM reste entièrement fonctionnelle.

---

## Données

| Produit | Source | Statut |
|---|---|---|
| Chaussettes | `chaussettes.json` du dépôt du défi | **Réel** : `webLabel`, `catchline`, `composition`, `functionalities` (bouclette), `careInstructions`, `guarantee`, `climateImpactKgCO2e`, `labTests`, prix et prix barré, `itemQuantity`, tailles, couleurs |
| Vélo | `velo.json` | **Exemple** : valeurs fictives (géométrie, composants, prix) à remplacer |
| Avis et créneaux atelier | Fictifs | Les créneaux sont calculés à partir de la date du jour |

> ⚠️ Les chiffres du vélo ne sont **pas** ceux du catalogue Decathlon. Ils servent à démontrer le moteur.

Toutes les données sont dans l'objet `P` du script, avec une entrée par produit :

```js
P.s = { name, brand, price, old, cat, sizes, cols,
        L: { d:{lead,pts}, p:{lead,pts}, e:{lead,pts} },  // texte par niveau
        rows: [[libellé, valeur, niveauMin]],             // fiche technique
        sc: [[scénario, conseil, [accessoires]]],         // mise en situation
        sv: [...], rv: [[prénom, note, niveau, texte]] }  // seconde vie, avis
```

---

## Ajouter ou modifier un produit

1. Ajoute une entrée dans `P` (copie `P.s` ou `P.b`).
2. Ajoute un bouton dans la barre de produits de `view()`.
3. Pour un produit technique avec géométrie, renseigne `geo` par taille. Sinon laisse le champ vide.

Pour brancher `velo.json`, mappe ses champs vers `name`, `price`, `rows`, `geo` et `L`.

## Brancher ta propre IA

La fonction `ask()` appelle l'API `sample` du viewer Claude. **Hors de claude.ai** cette API n'existe pas : la page affiche alors le message de repli. Pour la démo jury en dehors de Claude, remplace l'appel `sm.json(...)` par un `fetch` vers ton propre backend (clé API côté serveur, jamais dans la page) qui renvoie `{ accroche, points[3], conseil }`.

## Lancer en local

Ouvre `decathlon-cameleon.html` dans un navigateur récent. Aucune installation.

- Les polices viennent de Google Fonts, avec repli sur les polices système hors ligne.
- La synthèse audio dépend des voix du navigateur.
- La transition de morph demande un navigateur qui gère les View Transitions (Chrome et Edge ; sinon le rendu est instantané).

---

## Stack

HTML, CSS (variables, `color-mix`, grille), JavaScript sans framework, SVG généré, Web Speech API, View Transitions API.

## Pistes d'amélioration

- Brancher les vrais JSON et les vraies images Decathlon.
- Comparateur de tailles avec le cadre actuel de l'utilisateur.
- Tri des avis par un LLM qui analyse le texte (aujourd'hui : niveau déclaré dans chaque avis).
- Réservation d'atelier réelle, stock par magasin.
- Persistance des préférences d'accessibilité.

## Équipe

_À compléter : noms, hub, établissement._

## Crédits

Défi proposé par Decathlon Digital, apporté par le hub IUT du Littoral Côte d'Opale, dans le cadre de la Nuit de l'Info 2026. Les marques Decathlon, Artengo et Van Rysel appartiennent à leurs propriétaires.
