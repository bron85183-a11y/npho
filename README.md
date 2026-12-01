# Orbite — Préparation aux Olympiades Internationales de Physique (IPhO)

Un site statique complet, en français, pour préparer l'IPhO : guide pas à pas,
planning personnalisé, cours de physique, exercices corrigés, problèmes type
olympiades, examens blancs chronométrés et ressources triées.

Aucune installation, aucun compte, aucune base de données. Tout fonctionne dans le
navigateur, y compris hors ligne une fois le service worker activé.

---

## Démarrage rapide

### Option 1 — Ouvrir directement

Double-cliquez sur `index.html`.

Tout le contenu s'affiche, y compris les formules (MathJax est stocké localement).
Le service worker ne fonctionne pas avec le protocole `file://`, mais le site reste
lisible et utilisable.

### Option 2 — Serveur local (recommandé)

Avec Python :

```bash
cd C:\ipho-academy
python -m http.server 8000
```

Puis ouvrez <http://localhost:8000>.

Le serveur local active en plus :

- le service worker et le mode hors ligne ;
- l'installation en application (PWA) sur les navigateurs compatibles.

---

## Structure des fichiers

```text
ipho-academy/
├── index.html                  Accueil
├── guide.html                  Guide complet
├── planning.html               Planning personnalisé
├── cours.html                  Présentation des cours
├── cours-mecanique.html        Cours de mécanique
├── cours-electromagnetisme.html Cours d'électromagnétisme
├── cours-thermodynamique.html  Cours de thermodynamique
├── cours-optique-ondes.html    Cours d'ondes et d'optique
├── cours-quantique.html        Cours de quantique et relativité
├── exercices.html              Banque d'exercices
├── problemes.html              Problèmes type IPhO
├── examens.html                Examens blancs chronométrés
├── ressources.html             Ressources triées
├── 404.html                    Page d'erreur
├── favicon.svg                 Icône
├── manifest.webmanifest        Manifeste PWA
├── sw.js                       Service worker (cache hors ligne)
├── README.md                   Ce fichier
└── assets/
    ├── css/
    │   └── styles.css          Design complet, responsive et print
    ├── js/
    │   ├── main.js             Navigation, progression, animations
    │   ├── exercices.js        Banque d'exercices
    │   ├── planning.js         Générateur de planning
    │   └── exam.js             Chronomètre et auto-évaluation
    └── vendor/
        └── mathjax/
            └── tex-svg.js      Moteur mathématique local (2,1 Mo)
```

---

## Fonctionnalités

- **Guide complet** : format des épreuves, prérequis mathématiques, syllabus détaillé,
  méthode de résolution, épreuve expérimentale, calendrier, checklist, FAQ.
- **Planning sur mesure** : génération d'un plan hebdomadaire selon la date d'examen,
  les heures disponibles et le niveau.
- **Cours structurés** : neuf chapitres, formules clés, démonstrations, pièges, exemples.
- **Exercices gradués** : banque filtrable par thème et difficulté, indices et corrigés.
- **Problèmes type IPhO** : problèmes longs et ouverts en plusieurs parties.
- **Examens blancs** : sujet complet en conditions réelles, chronomètre intégré,
  barème officiel et auto-évaluation.
- **Ressources** : livres, annales, sites, outils de calcul et chaînes vidéo.
- **Hors ligne** : MathJax local + service worker.
- **Impression** : feuille de style dédiée (`@media print`).
- **Accessibilité** : navigation clavier, liens d'évitement, contrastes, `aria-*`.
- **Progression locale** : cases à cocher persistantes dans `localStorage`.

---

## Progression et données locales

Le site n'envoie aucune donnée. Les éléments suivants sont stockés uniquement dans
le `localStorage` du navigateur :

| Clé | Contenu |
| --- | --- |
| `orbite.check.*` | Cases à cocher des modules |
| `orbite.exam.timer.v1` | État du chronomètre |
| `orbite.exam.scores.v1` | Notes d'auto-évaluation |

Pour tout effacer : outils de développement du navigateur → Application →
Local Storage → supprimer les clés `orbite.*`.

---

## Mise à jour du cache hors ligne

Après une modification des fichiers, incrémentez la version du cache dans `sw.js` :

```js
const CACHE = 'orbite-v2';
```

---

## Droits et crédits

- Le code et les contenus pédagogiques originaux de ce site peuvent être réutilisés
  librement à des fins éducatives, avec mention de la source.
- Les théorèmes et résultats physiques cités sont dans le domaine public.
- Les énoncés officiels de l'IPhO restent la propriété de leurs auteurs ; le site
  renvoie vers les sources officielles plutôt que de les reproduire.
- Ce site est indépendant et n'est affilié ni au comité de l'IPhO, ni à aucune
  institution.

---

## Compatibilité

Testé pour les navigateurs modernes :

- Chrome / Edge / Firefox / Safari récents ;
- responsive de 320 px à 1920 px ;
- JavaScript requis pour les filtres, la progression, le planning, le chronomètre et la PWA ;
- sans JavaScript, les cours, le guide et une partie des contenus restent lisibles.

---

Bon entraînement — et n'oubliez pas : **chercher avant de lire la solution**.