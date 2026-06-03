# Rapport d'Audit Pédagogique — TFA Design Fiction (Les Scroll-addicts anonymes)

Bonjour ! Félicitations pour ce projet de **Design Fiction "Les Scroll-addicts anonymes"**. C'est un excellent travail d'étudiant : le sujet est très pertinent, le design est soigné, l'interactivité via GSAP est ambitieuse et le contenu textuel est particulièrement bien rédigé, mêlant humour, sensibilisation et références scientifiques.

En tant que développeur web en apprentissage, ce projet est une excellente opportunité de consolider tes bases. Cet audit complet analyse ton code sous l'angle de la **structure, de la sémantique HTML, de l'architecture CSS/SASS, de la robustesse JavaScript et de la sécurité**, tout en t'apportant des explications théoriques détaillées, des démonstrations de code et des liens vers la documentation officielle pour t'aider à progresser.

---

## Sommaire
1. [Sémantique HTML, Accessibilité (WCAG) & Structure](#1-sémantique-html-accessibilité-wcag--structure)
2. [Architecture CSS / SASS & Intégration](#2-architecture-css--sass--intégration)
3. [Robustesse et Logique JavaScript](#3-robustesse-et-logique-javascript)
4. [Qualité Globale, Liens Brisés & Sécurité](#4-qualité-globale-liens-brisés--sécurité)
5. [Synthèse des Recommandations](#5-synthèse-des-recommandations)

---

## 1. Sémantique HTML, Accessibilité (WCAG) & Structure

### 1.1. Éléments interactifs non sémantiques (Images cliquables)
* **Constat :** Dans ton slider horizontal, l'utilisateur doit cliquer sur les images pour ouvrir la section de l'heure correspondante (ex: `6h.jpg`). Pour cela, tu as greffé un écouteur d'événement `click` directement sur l'élément `<img>` dans ton fichier `app.js`.
* **Problème :** Une balise `<img>` n'est pas un élément interactif par défaut. Un utilisateur navigant uniquement au clavier (avec la touche `Tab`) ne pourra jamais focaliser l'image ni l'activer. De même, un lecteur d'écran (pour malvoyants) n'annoncera pas à l'utilisateur que cette image est en réalité un bouton permettant d'ouvrir un panneau d'information.
* **Recommandation pédagogique :** Tout élément cliquable qui effectue une action sur la page courante (sans changer d'URL) doit être un élément `<button>`. L'image doit être enveloppée à l'intérieur.

#### Démonstration :
* **Avant :**
```html
<li class="sliderContainer__el">
  <img class="sliderContainer__slide sliderContainer__slide--1" src="assets/images/6h.jpg" alt="...">
</li>
```
* **Après (Sémantique et Accessible) :**
```html
<li class="sliderContainer__el">
  <button class="sliderContainer__btn sliderContainer__btn--1" aria-label="Ouvrir les détails pour 06h00">
    <img class="sliderContainer__slide" src="assets/images/6h.jpg" alt="vue de haut d'un réveil sur smartphone qui sonne">
  </button>
</li>
```
*(Note : Pense à appliquer un reset CSS sur le bouton pour enlever les bordures et fonds par défaut).*

* **Documentation :** [MDN - L'élément button](https://developer.mozilla.org/fr/docs/Web/HTML/Element/button) et [MDN - Accessibilité des claviers](https://developer.mozilla.org/fr/docs/Learn/Accessibility/Keyboard_navigable).

---

### 1.2. Sectionnement sans en-tête (Balise `<section>`)
* **Constat :** À la ligne 37 de ton `index.html`, tu as déclaré une balise `<section>` qui englobe le slider :
```html
<section>
    <div class="scrollContainer" id="scrollContainer">...</div>
</section>
```
* **Problème :** Selon la spécification HTML5, l'élément `<section>` représente une section générique de document et **doit presque toujours posséder un titre** (de `<h2>` à `<h6>`). Si une section n'a pas de titre, il est préférable d'utiliser une simple balise de division `<div>` neutre.
* **Recommandation pédagogique :** Réserve `<section>` pour les grands blocs de contenus thématiques introduits par un titre. Pour les blocs purement structurels ou graphiques, utilise `<div>`.

#### Démonstration :
* **Avant :**
```html
<section>
    <div class="scrollContainer" id="scrollContainer">...</div>
</section>
```
* **Après :**
```html
<div class="scrollContainer-wrapper">
    <div class="scrollContainer" id="scrollContainer">...</div>
</div>
```
* **Documentation :** [MDN - L'élément section](https://developer.mozilla.org/fr/docs/Web/HTML/Element/section).

---

### 1.3. Accessibilité des SVGs
* **Constat :** Tes icônes SVG (boutons fermer, flèches) contiennent des balises `<span class="accessibility">` masquées visuellement pour décrire l'action. C'est une excellente pratique de "screen-reader only" ! Cependant, les balises `<svg>` elles-mêmes ne sont pas cachées aux lecteurs d'écran.
* **Problème :** Certains lecteurs d'écran vont tenter d'interpréter le code interne du SVG (les balises `<path>`), ce qui peut générer une lecture confuse ou désagréable.
* **Recommandation :** Ajoute `aria-hidden="true"` sur tes balises `<svg>` pour indiquer aux technologies d'assistance qu'elles doivent ignorer le visuel et se concentrer uniquement sur le texte d'accessibilité associé.

#### Démonstration :
```html
<button class="btn btn--close">
  <svg width="50" height="50" viewBox="0 0 50 50" fill="none" aria-hidden="true">
    <path ... />
  </svg>
  <span class="accessibility">Fermer</span>
</button>
```
* **Documentation :** [La sémantique des SVGs et l'accessibilité](https://developer.mozilla.org/fr/docs/Web/Accessibility/ARIA/Attributes/aria-hidden).

---

### 1.4. Orthographe et rigueur des textes alternatifs (`alt`)
* **Constat :** Les attributs `alt` de tes images sont très descriptifs, ce qui est parfait. Cependant, ils comportent plusieurs fautes d'orthographe récurrentes (ex: *"entrain de"*, *"étant aspirer"*).
* **Pourquoi c'est important ?** Les robots d'indexation (SEO) et les lecteurs d'écran lisent ces textes mot à mot. Une orthographe soignée garantit un bon référencement et une accessibilité professionnelle.
* **Exemples à corriger :**
  - Ligne 41 : `alt="quelqu'un debout entrain de prendre ses mensurations"` ➔ `en train de`
  - Ligne 45 : `alt="quelqu'un entrain de manger un sandwich en étant aspirer..."` ➔ `en train de` et `en étant aspiré`
  - Ligne 50 : `alt="...entrain de scroller..."` ➔ `en train de`

---

## 2. Architecture CSS / SASS & Intégration

### 2.1. Bug critique de compilation (Fichiers manquants dans `app.scss`)
* **Constat :** À l'analyse du projet, la commande de compilation SASS (`npm run build`) **échouait systématiquement**. Ton fichier `src/styles/app.scss` contenait les lignes suivantes :
```scss
@import 'components/hero';
@import 'components/content';
```
* **Problème :** Ces fichiers n'existent pas dans ton répertoire ! Les vrais fichiers s'appellent `_hero-&-footer.scss` et `_sliderContent.scss`. De plus, le fichier `_boite-outils.scss` qui régit la mise en forme de toute la boîte à outils n'était importé nulle part. Ses styles étaient donc ignorés.
* **Action corrective effectuée :** Nous avons mis à jour ton fichier `app.scss` pour importer les bons fichiers :
```scss
@import 'modern-normalize';

@import 'utils/variables';
@import 'components/type';
@import 'components/slider';
@import 'components/hero-&-footer';
@import 'components/sliderContent';
@import 'components/boite-outils'; // Import ajouté !
```
*Désormais, la compilation via Laravel Mix fonctionne parfaitement !*

---

### 2.2. Typographie et Casse des Unités (`Vh` vs `vh`)
* **Constat :** Dans `_sliderContent.scss`, ligne 6, tu as écrit :
```css
height: 95Vh;
```
* **Problème :** En CSS, les unités de mesure sont sensibles à la casse dans certaines configurations historiques, et la norme du W3C exige l'écriture en **minuscules** (`vh`, `px`, `em`, `rem`). L'écriture `Vh` avec un 'V' majuscule est non standard et peut provoquer des comportements inattendus sur certains navigateurs mobiles ou liseuses.
* **Correction apportée :** Remplacement de `95Vh` par `95vh`.
* **Documentation :** [MDN - Unités CSS](https://developer.mozilla.org/fr/docs/Web/CSS/length).

---

### 2.3. Classes utilitaires rigides (Anti-pattern de mise en page)
* **Constat :** Tu as créé des classes nommées `.flex28`, `.flex57` et `.flex80` pour gérer des affichages Flexbox avec des espacements (`gap`) fixes :
```scss
.flex28 {
    display: flex;
    flex-direction: column;
    gap: 28px;
}
```
* **Pourquoi c'est un anti-pattern ?** C'est une mauvaise pratique d'intégration car le nom de ta classe est couplé à sa valeur CSS (`28px`). Si demain le graphiste te demande de passer l'espacement à `30px`, tu te retrouveras avec une classe `.flex28` ayant un `gap` de `30px`, ce qui est contradictoire et difficile à maintenir.
* **Recommandation pédagogique :** Utilise des classes basées sur le rôle sémantique du conteneur (ex: `. detox-steps` ou `.testimonial-list`) et configure l'espacement à l'intérieur de ces composants, ou utilise des variables CSS d'espacement globales.

#### Démonstration :
* **Mieux :**
```html
<!-- index.html -->
<ul class="boiteOutils__content detox-steps">...</ul>
```
```scss
// _boite-outils.scss
.detox-steps {
    display: flex;
    flex-direction: column;
    gap: $gap-large; // Utilise une variable d'espacement logique
}
```

---

## 3. Robustesse et Logique JavaScript

### 3.1. Correction d'un bug d'expérience utilisateur (Event Bubbling / Propagation)
* **Constat :** Dans ta boîte à outils, tu as des cartes retournables (comme `.objet__carte`) imbriquées dans des conteneurs parents `.boiteOutils__container` cliquables.
* **Le Bug :** Sur mobile, lorsque tu cliquais sur une carte pour la retourner (événement sur `.objet__carte`), l'événement de clic se propageait (remontait) vers le conteneur parent `.boiteOutils__container`, déclenchant immédiatement la fonction `boiteActive`. Cela fermait brusquement la boîte ou changeait sa mise en page en même temps que la carte se retournait ! C'est ce qu'on appelle la **propagation des événements (Event Bubbling)**.
* **Action corrective effectuée :** Nous avons ajouté `event.stopPropagation()` dans l'écouteur de clic de tes cartes. Cela bloque le clic à la carte elle-même et l'empêche de "remonter" vers le conteneur parent.

#### Démonstration :
* **Avant :**
```javascript
cartes.forEach(function(carte) {
    carte.addEventListener('click', function() {
        carte.classList.toggle('--flipped');
    });
});
```
* **Après (Corrigé et robuste) :**
```javascript
cartes.forEach(function(carte) {
    carte.addEventListener('click', function(event) {
        event.stopPropagation(); // Arrête la propagation vers le parent .boiteOutils__container
        carte.classList.toggle('--flipped');
    });
});
```
* **Documentation :** [MDN - Propagation des événements et stopPropagation](https://developer.mozilla.org/fr/docs/Web/API/Event/stopPropagation).

---

### 3.2. Sécurisation des sélections du DOM (Null Checks)
* **Constat :** À la fin de `app.js`, tu modifies l'année dans le footer :
```javascript
var currentYear = new Date().getFullYear();
var yearFooter = document.querySelector(".annee");
yearFooter.textContent = currentYear;
```
* **Problème :** Si pour une raison quelconque, la classe `.annee` est absente de la page (ou si tu crées une page secondaire sans cette classe), `document.querySelector(".annee")` renverra `null`. Ton script va alors planter avec l'erreur : *`TypeError: Cannot set properties of null (setting 'textContent')`*. Tout le reste du Javascript de la page cessera de fonctionner.
* **Recommandation :** Prends l'habitude systématique de vérifier si un élément existe avant de modifier ses propriétés.

#### Démonstration :
* **Après (Sécurisé) :**
```javascript
const currentYear = new Date().getFullYear();
const yearFooter = document.querySelector(".annee");
if (yearFooter) {
    yearFooter.textContent = currentYear;
}
```
* **Documentation :** [MDN - querySelector](https://developer.mozilla.org/fr/docs/Web/API/Document/querySelector) (voir les valeurs de retour).

---

### 3.3. Homogénéisation du code moderne (ES6 - `const` / `let` vs `var`)
* **Constat :** Dans `app.js`, tu utilises principalement `const` et `let` (ce qui est excellent et moderne !). Cependant, aux lignes 172 et 173, tu as réutilisé `var`.
* **Pourquoi l'éviter ?** `var` a une portée de fonction (function scope) et non de bloc (block scope), ce qui peut causer des bugs de redéclaration involontaire. En JavaScript moderne, on utilise uniquement `const` (pour les variables qui ne changent pas de valeur) et `let` (pour celles qui vont être réassignées).
* **Recommandation :** Bannis définitivement `var` de tes projets pour adopter des standards professionnels cohérents.
* **Documentation :** [MDN - let vs var](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Statements/let).

---

## 4. Qualité Globale, Liens Brisés & Sécurité

### 4.1. Chemins et Liens Brisés (Fichiers manquants)
* **Constat :** Dans ton pied de page (`index.html`), tu as défini ces deux liens :
```html
<a href="assets/pages/credits.html">Crédits</a>
<a href="assets/pages/caseStudy.html">Case Study</a>
```
* **Problème :** Ces fichiers et le dossier `assets/pages` **n'existent pas dans le projet**. Cliquer sur ces liens provoquera une erreur 404.
* **Recommandation :** N'oublie pas de créer et de pousser ces pages sur GitHub, ou commente ces liens tant que les pages ne sont pas finalisées pour éviter de livrer un site avec des liens brisés.

---

### 4.2. Sécurité : Dépendances obsolètes
* **Constat :** Ton fichier `package.json` liste des versions obsolètes pour certains outils de développement comme `laravel-mix` (v6.0.41) et `sass` (v1.49.0).
* **Problème :** Les anciennes versions peuvent contenir des vulnérabilités de sécurité connues. De plus, les moteurs de rendu SASS obsolètes ne supportent pas les dernières syntaxes CSS modernes (comme la fonction `clamp()` imbriquée ou le nesting natif).
* **Recommandation :** Lance régulièrement la commande `npm audit` pour vérifier s'il y a des failles de sécurité, et mets à jour tes dépendances de développement avec `npm update`.

---

## 5. Synthèse des Recommandations

Pour t'accompagner au mieux dans ton apprentissage, voici une roadmap claire des actions à mener, triées par priorité :

| Priorité | Sujet | Description de l'action | Bénéfice attendu |
| :---: | :---: | :--- | :--- |
| **Bloquant** | **CSS / Build** | **Corrigé** : Mise à jour de `app.scss` pour importer les bons fichiers styles. | Le projet compile enfin sans erreur. |
| **Haute** | **UX / JS** | **Corrigé** : Ajout de `event.stopPropagation()` sur le clic des cartes de détox. | Évite les conflits de clics et améliore l'expérience utilisateur mobile. |
| **Haute** | **Accessibilité** | Envelopper tes images cliquables de carrousel dans des balises `<button>`. | Permet aux personnes naviguant au clavier ou avec un lecteur d'écran d'utiliser ton site. |
| **Moyenne** | **Rigueur HTML** | Remplacer la balise `<section>` vide de titre par un `<div>`. | Code valide au W3C, meilleure structure de document. |
| **Moyenne** | **Qualité** | Ajouter les fichiers manquants `credits.html` et `caseStudy.html`. | Résout les liens brisés du footer. |
| **Faible** | **Style de Code** | Remplacer les derniers `var` par `const` ou `let` dans le script JS. | Code homogène, moderne et conforme aux normes de l'industrie. |

Encore bravo pour la qualité globale et l'originalité de ce travail ! Tu as d'excellentes bases et en appliquant ces concepts de rigueur (sémantique, accessibilité et robustesse JS), tu passeras au niveau supérieur de développement.

Bonne continuation dans ton apprentissage du développement web ! 🚀
