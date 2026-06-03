# Les Scroll-addicts anonymes (S.A.A.) — Projet de Design Fiction

## 🌐 Site en ligne
Accédez à la démonstration en ligne du projet : [https://ninongossiaux1.be/projets/tfa/](https://ninongossiaux1.be/projets/tfa/)

---

## 📝 Présentation du Projet
Ce site web est un projet d'étudiant réalisé dans le cadre du cours d'IDD (Interface Design and Development). Il s'agit d'une œuvre de **Design Fiction** sur le thème de l'hyperconnexion et de la dépendance aux smartphones. 

À travers une routine quotidienne interactive de 24 heures découpée heure par heure, l'utilisateur est invité à comparer **"La vie en ligne"** (marquée par le scroll compulsif, l'anxiété et la surstimulation de l'IA) et **"La vie hors ligne"** (plus calme, saine et ancrée dans le réel). Chaque étape s'accompagne d'une rubrique **"La science infuse"** qui apporte un éclairage scientifique sur les mécanismes neurologiques, psychologiques et sociétaux de l'addiction numérique.

Le site intègre également une boîte à outils pratique (kit de détox numérique, témoignages, conseils) pour accompagner les personnes souhaitant réduire leur temps d'écran.

---

## 📂 Structure du Projet
Le projet est organisé de la manière suivante :

```text
├── README.md               # Présentation et documentation du projet
├── rapport_audit.md        # Audit complet (qualité, structure, sémantique, JS/CSS, sécurité)
├── webpack.mix.js          # Configuration de Laravel Mix pour le build
├── package.json            # Dépendances NPM et scripts de build
├── dist/                   # Dossier de production auto-généré après compilation
└── src/                    # Fichiers sources du site
    ├── index.html          # Page d'accueil principale
    ├── assets/             # Ressources médias (images SVG, JPG, etc.)
    ├── scripts/
    │   └── app.js          # Logique d'interaction (Slider GSAP, boîte à outils, boutons)
    └── styles/
        ├── app.scss        # Point d'entrée SASS centralisant tous les modules
        ├── utils/
        │   └── _variables.scss # Variables SASS globales (couleurs, polices)
        └── components/
            ├── _type.scss          # Styles typographiques généraux et resets globaux
            ├── _slider.scss        # Mise en page du slider horizontal interactif
            ├── _sliderContent.scss # Styles des pop-ups d'heures de la journée
            ├── _hero-&-footer.scss # Styles de l'en-tête et du pied de page
            └── _boite-outils.scss  # Styles de la boîte à outils interactive
```

---

## 🛠️ Installation et Utilisation

### Prérequis
- [Node.js](https://nodejs.org/) (version LTS recommandée)
- NPM (inclus avec Node.js)

### Installation des dépendances
Pour installer les modules et les outils de compilation du projet, exécutez la commande suivante à la racine :
```bash
npm install
```

### Commandes de Développement et Build
Les scripts suivants sont configurés dans le projet :

- **Lancer le serveur de développement local :**
  ```bash
  npm run start
  # ou : npx mix watch
  ```
  Cette commande compile automatiquement vos fichiers SASS et JS en tâche de fond à chaque modification et lance un serveur local synchronisé via **BrowserSync**.

- **Compiler le projet pour la production :**
  ```bash
  npm run build
  ```
  Nettoie le dossier `dist/`, copie les fichiers HTML et assets récents, compile, auto-préfixe le SASS et rassemble le Javascript dans un bundle de production prêt à être déployé.

- **Nettoyer le dossier de distribution :**
  ```bash
  npm run clean
  ```

---

## 🔍 Audit & Recommandations Pédagogiques
Pour consulter l'audit complet du codebase (analyse sémantique, accessibilité WCAG, architecture CSS/SASS, gestion de la propagation JS et sécurité), veuillez lire le fichier dédié :
👉 **[rapport_audit.md](./rapport_audit.md)**

---

## ⚠️ Notes Techniques
* La minification des assets est débrayée par défaut à des fins de lisibilité et d'évaluation pédagogique.
* Le projet utilise la bibliothèque **GSAP** (GreenSock Animation Platform) et son plugin **ScrollTrigger** pour piloter l'animation fluide de défilement horizontal.
* Un reset normalisé moderne (`modern-normalize`) est appliqué pour garantir une mise en page homogène sur tous les navigateurs.
