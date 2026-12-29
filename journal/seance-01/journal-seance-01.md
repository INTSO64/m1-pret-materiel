# Journal de la séance 1 : HTML, CSS et Bootstrap

| | |
|---|---|
| **Numéro ETU** | ETU002735 |
| **Nom et prénom** | RABE Ivo Kilonga Mihary |
| **Date** | 21/12/2026 |
| **Durée réelle** | 1 h |
| **Dépôt public** | https://github.com/INTSO64/m1-pret-materiel |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md` |
| **Dernier commit** | bab78b |

---

## 1. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☒ | ☐ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☒ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☒ | ☐ |
| Grille Bootstrap | ☐ | ☒ | ☐ | ☐ |
| Tests responsive | ☐ | ☒ | ☐ | ☐ |

---

## 2. Journal des étapes

Une ligne par étape, remplie pendant le travail.

| Heure | Partie | Actions réalisées | Difficulté rencontrée | Solution trouvée |
|---|---|---|---|---|
| 19:15 | 1 | Les 14 trous dans la page `liste.html ` complétés | Je ne connais pas les détails des balises sans attributs | Documentation sur les balises, les possibilitées d'attributs et ses significations |
| 22:40 | 2 | Les trous et les équipements dans `formulaire.html` sont complétés. Les tests sont faits | | |
| 23:41 | 3 | Les CSS suivant le cahier des charges ont été appliqués en utilisant Bootstrap uniquement, pas de css personnalisé | Je ne connais pas bien les significations des classes de grilles dans Bootstrap. | Lire la documentation de Bootstrap et demander l'IA si il je ne comprends pas. |
| 14:24 | 4 | Correction du responsive des champ dans `formulaire.html`. Le capture des écrans pour 360px, 768px, 1280px | J'ai essayé de faire le positionnement des élements dans les pages en utilisant juste les grilles et cela ne renvoyait pas le css voulu. | J'ai recherché les balises à utiliser dans la documentation de Bootstrap, j'ai aussi demandé a l'IA d'expliquer la balise adaptée. |
| 20:38 | 5 | La page `detail.html` a été constuit à partir de la maquette donnée | Difficulté dans l'ajustement des espacement comme dans la maquette. | Demandé à l'IA d'expliquer pourquoi est ce qu'il y a un espace vide dans le div de la ligne que je manipule |
| 23:22 | 6 | Activation du changement de thème claire/sombre dans toutes les pages. | | |

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse : `meta viewport` indique au navigateur mobile d'utiliser la largeur réelle de l'écran. Sans cette balise, le téléphone affiche la page comme sur un ordinateur, puis la réduit : tout devient minuscule.
> Il faut séparer `thead` et `tbody` pour mieux structurer les données. Cela facilite aussi la séléction des parties du tableau dans CSS. On peut ajouter plusieurs `tbody` dans un même table pour bien regrouper les informations dans le tableau si nécessaire.

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse : La différence entre `id` et `name` est que `id` sert à identifier un élément unique dans une page HTML dans css par exemple alors que `name` est un nom qui sert à passer et récupérer un donnée d'un champ via un formulaire. C'est `name` qui servira à PHP.

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse : La navigation se replie à partir de 768 px. La classe qui commande ce seuil est `.navbar-expand-sm`

---

## 3. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

### Échange n° 1

- **Partie / niveau** : partie 1, niveau 1
- **Essai seul avant le prompt** (durée, résultat) : 10min. J'ai chercher le résultat en tappant "html:5" dans l'éditeur de code et cela a mis "lang="en"" et "charset="UTF-8"".
- **Prompt envoyé** : Quelles sont les possibilités de remplissage attributs "lang="___""" et "charset="___"" dans html. Quelles sont ses significations?
- **Réponse retenue** (résumé) : l'attribut "lang=___" permet de définir la langue du contenu de la balise, elle peut être différente pour chaque balise dans une page.
L'attribut "charset" permet de définir l'encodage qu'on utilise dans la page. L'encodage permet d'afficher correctement les caractères et les symboles pour que cela ne soit pas interpreté autrement par le navigateur.
- **Réponse rejetée ou modifiée**, avec la raison :
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) : 
- **Apprentissage** (une phrase, avec vos mots) : on peut préciser la langue du contenu de chaque balise dans une page, elle peut être différente pour chaque balise.
L'encodage "UTF-8" est recommandé pour les documents HTML car il est l'encodage universel pour les documents HTML.

### Échange n° 2

- **Partie / niveau** : partie 3, niveau 2
- **Essai seul avant le prompt** : utilisation des balises de Bootstrap
- **Prompt envoyé** : Quelles sont les possibilités (niveau code) pour qu'une balise Bootstrap ne renvoi pas le style voulu? Explique la balise "ul class="navbar-nav me-auto mb-2 mb-lg-0"".
- **Réponse retenue** : Le style de Bootstrap peut n'apparaît pas parce que la classe n'existe pas dans la version 5 mais dans la version 6. Les attributs "me-auto mb-2 mb-lg-0" servent à organiser la disposition une liste de liens de navigation dans une barre de menu: mb: margin-bottom, on peut definir la marge selon un point d'arret specifique (ex: mb-lg-0 c'est à dire: on met margin-bottom à 0 au point d'arrêt lg).
- **Réponse rejetée ou modifiée** : un conflit avec une autre bibliothèque était proposé, mais ici on utilise que Bootstrap.
- **Vérification effectuée** : quelle est la version de Bootstrap chargée dans le code et quelle version j'utilise pour la documentation.
- **Apprentissage** : On doit utiliser les syntaxes et classes dans la version chargée dans la balise "meta" et dans Javascript. On lit les attributs à comme des propriétés css.

### Échange n° 3

- **Partie / niveau** : partie 4, niveau 2
- **Essai seul avant le prompt** : Essai avec les balises dans la documentation.
- **Prompt envoyé** : quelle est la façon recommandée pour contrôler les bordures d'un élément en bootstrap? Le mettre dans une table ou dans un <span class="border-...">? et comment contrôler la texture de la bordure? Comment bien structurer la page si on utilise plusieurs row et col qui se suivent.
- **Réponse retenue** : 
- **Réponse rejetée ou modifiée** : L'IA proposait de modifier les bordures selon les points d'arrêt, ce qui n'est pas nécessaire.
- **Vérification effectuée** : Suppression de la classe "row" au dessus de "row" pour éviter les gouttières que cela met par défaut.
- **Apprentissage** : Bootstrap recommande déja la structure (container->row->col->row) et le respecter.

### Échange n° 4

- **Partie / niveau** : partie 5, niveau 2
- **Essai seul avant le prompt** : Essai avec les balises dans la documentation.
- **Prompt envoyé** : Dans la première ligne "<div class="row mb-3">", pourquoi est ce que son contenu ne prend pas toute la largeur du div mais laisse un petit espace alors que je définit déjà la largeur des colonnes?
- **Réponse retenue** : la class row met une gouttière par défaut pour l'espacement de sont contenu, la somme des points d'arrêt des colonnes dans la classe row ne fait pas 12 et certaines colonnes ne peut pas supporter leurs contenus.
- **Réponse rejetée ou modifiée** : 
- **Vérification effectuée** : j'ai essayer pour toutes les possibilités de la classe "row".
- **Apprentissage** : On est pas obligé de définir la largeur des colonnes mais on peut juste mettre la classe "col" ou "col-auto" sans chiffre pour laisser Bootstrap la boîte selon son contenu.

### Échange n° 5

- **Partie / niveau** : partie 6, niveau 3
- **Essai seul avant le prompt** : 
- **Prompt envoyé** : Comment activer le thème sombre avec bootstrap en utilisant "data-bs-theme="dark""?
- **Réponse retenue** : Le changement de thème par l'attribut  `data-bs-theme="dark"` est disponible à partir de la version `5.3` de Bootstrap, et pour activer le thème sombre il faut ajouter l'attribut `data-bs-theme="dark"` sur la balise <html> et Bootstrap ajuste automatiquement les couleurs des composants de la page.
- **Réponse rejetée ou modifiée** :     
- **Vérification effectuée** : j'ai d'abord mis la classe `data-bs-theme="dark"` sur la balise html si le thème sombre fonctionne.
- **Apprentissage** : Bootstrap ajuste automatiquement les couleurs claires/sombres par `data-bs-theme="dark"` à condition de ne pas mettre des classes fixes (claires ou sombres) sur les composants.

*(Dupliquez le bloc autant de fois que nécessaire.)*

---

## 4. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l'éviter |
|---|---|---|---|
| Le contenu du div garde une espace vide mais ne prenait pas toute la largeur du div alors que j'organie déja la ligne avec "row" et "col"| L'attribut "row" met une gouttière dans le div | J'ai mis g-0 (gap: 0) pour supprimer la gouttière par défaut pour que le contenu prenne toute la largeur. | Ne pas mettre un "row" directement dans un "row" mais respecter la structure (container->row->col->row),  |
| L'espacement des div ne correspond pas à celui dans la maquette, certains div s'entassent | La somme des colonnes ne fait pas 12  | On a mis "col" ou "col-auto" pour répartir automatiquement la largeur | ne pas toujours predéfinir la largeur des colonnes mais adapter selon le contexte. |
---

## 5. Défi de niveau 3 (si réalisé)

- **Défi choisi** (A, B, C ou D) : A
- **Démarche suivie** : j'ai d'abord mis la classe `data-bs-theme="dark"` sur la balise html si le thème sombre fonctionne, ensuite j'ai mis le boutton qui change le thème en claire ou sombre par Javascript. J'ai copier pour toutes les pages.
- **Résultat** (captures dans `journal/seance-01/captures/`) :
- **Limites constatées** : Si on est on mode sombre, quand on change de page, le thème devient claire. 

Pour le défi C (Tailwind), complétez la comparaison :

| Critère | Bootstrap | Tailwind |
|---|---|---|
| Nombre de classes sur la page liste | | |
| Lisibilité du HTML | | |
| Rapidité pour obtenir un premier résultat | | |
| Liberté de personnalisation | | |

---

## 6. Auto-évaluation finale (sans IA, de mémoire)

**1. Quatre balises sémantiques de structure et leur rôle**

> `<header></header>`, `<nav></nav>`, `<main></main>`, `<footer></footer>`

**2. Pourquoi associer `label` et champ avec `for` et `id` ?**

> On associe `label` et champ avec `for` et `id` pour associer le `label` au champ. Cela permet à l'utilisateur de cliquer sur le label pour focus sur le champ sans à appuyer sur le champ.

**3. Effet de `col-md-6` à 500 px, puis à 900 px**

> `col-md-6` fait prendre 100% de la largeur à 500px, et à 900px 50% de la largeur

**4. Différence entre `container` et `container-fluid`**

> `container` met par défaut la largeur maximale selon la taille de l'écran et `container-fluid` met toujours max-width: 100%

**5. Priorité entre `style.css` et Bootstrap pour une même propriété**

> Pour une même propriété celui qui est chargé la dernière a la priorité sauf si l'un a un `!important`.

**6. Intérêt et coût d'un framework CSS**

> L'interêt d'un Framework CSS est de pouvoir coder vite et d'avoir une interface uniforme dans toute les pages sans avoir à faire tous les CSS à la main. Les Framework CSS facilitent aussi le `responsive design` des page pour l'utilisation dans différentes tailles d'écran. Son coût est l'apprentissage de la convention et des règles de base du Framework.

---

## 7. Bilan

- **Une notion maintenant claire** : utilisation des classes `sm`, `md`, `lg` et des attributs css comme `margin`, `padding`, `gap`
- **Une notion encore floue** : 
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) : 
- **Part du travail assistée par l'IA** (estimation en %) : 50%
- **Question à poser en début de séance 2** : Qu'est ce qu'on doit apprendre par cœur et qu'est ce qu'on doit lire dans la documentation?

### Niveau perçu après la séance

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☒ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☒ | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☒ | ☐ |
| Tests responsive | ☐ | ☐ | ☒ | ☐ |

---

## 8. Liste de contrôle avant rendu

- [X] Pages validées sans erreur
- [X] Numéro ETU renseigné en tête de journal
- [X] Journal placé dans `journal/seance-01/` du dépôt public
- [X] Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`
- [X] Sources placées dans `seance-01/`, commits poussés
- [ ] Tag `seance-01` créé et poussé
