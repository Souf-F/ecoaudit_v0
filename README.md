# 🌿 ECO-AUDIT — Les Corrompus

> Serious game d'enquête anti-corruption au sein d'une entreprise de traitement des déchets industriels.

![EcoLogic Déchets SA](https://i.imgur.com/4aRUL1P.png)

---

## 📋 Présentation

**Eco-Audit : Les Corrompus** est un serious game pédagogique conçu pour sensibiliser les équipes aux risques de corruption en entreprise. Plongé dans l'univers d'**EcoLogic Déchets SA**, une entreprise fictive de traitement et valorisation des déchets industriels, le joueur incarne un auditeur interne chargé d'identifier trois collaborateurs corrompus avant que le scandale n'éclate.

Ce projet a été conçu et développé dans le cadre d'un **projet de fin d'études** par une équipe de 9 étudiants.

---

## 🎯 Objectifs pédagogiques

- Comprendre les différentes formes de corruption en entreprise
- Identifier les signaux d'alerte (red flags) dans un contexte professionnel
- Sensibiliser aux conséquences juridiques et financières de la corruption
- Développer le sens critique et l'analyse des comportements suspects
- Illustrer l'importance de la conformité et du code éthique en entreprise

---

## 🎮 Gameplay

### Déroulement

| Étape | Description |
|-------|-------------|
| **01 — Briefing** | Découverte du contexte de l'enquête et des règles du jeu |
| **02 — Investigation** | Consultation des fiches des 10 collaborateurs via l'organigramme |
| **03 — Interrogatoire** | Pose de 3 questions par personnage, révélation des indices |
| **04 — Vote** | Désignation des 3 suspects avant la fin du timer |
| **05 — Résultats** | Révélation des vrais coupables, cas réels et sanctions |

### Règles

- ⏱ **15 minutes** maximum pour rendre votre verdict
- 📂 Débloquer un indice coûte **-1 minute** sur le temps restant
- ✅ Interrogez au moins **5 collaborateurs** avant de voter
- 🎯 Désignez exactement **3 suspects**
- 🔍 Basez-vous uniquement sur les indices révélés

---

## 👥 Les 10 collaborateurs d'EcoLogic Déchets SA

### Les 3 corrompus

| Personnage | Rôle | Type de corruption |
|------------|------|--------------------|
| **Sarah Martinez** | Responsable RH | Conflit d'intérêts — contrats attribués à l'agence de son frère |
| **Jeanne Petit** | Responsable Achats | Cadeaux et invitations prohibés de fournisseurs |
| **Marc Leclerc** | Développement Contrats Municipaux | Paiements illicites déguisés en frais de conseil |

### Les 7 innocents

| Personnage | Rôle |
|------------|------|
| Philippe Roux | Directeur Général |
| Antoine De Veyrac | Directeur des Sites de Traitement |
| Sophie Moreau | Responsable RSE |
| Laura Simon | Responsable Conformité |
| Kevin Nguyen | Systèmes & Traçabilité |
| Julie Fontaine | Communication Interne |
| Paul Thomas | Stagiaire Audit Interne |

---

## 🔍 Mécaniques de jeu

### Organigramme interactif
Navigation hiérarchique entre les collaborateurs avec détection des liens au survol. Survolez un personnage pour révéler ses connexions au sein de l'équipe.

### Dossiers confidentiels
Chaque collaborateur dispose d'un dossier confidentiel débloquable (au coût d'une minute) contenant une **photo d'enquête** prise en filature et un **indice volontairement ambigu** pour brouiller les pistes.

### Interrogatoire
3 questions spécifiques par personnage avec des réponses qui peuvent innocenter ou incriminer selon l'interprétation.

### Liens entre personnages
Chaque fiche révèle les connexions professionnelles et relationnelles entre les collaborateurs — des liens qui peuvent s'avérer décisifs dans l'enquête.

---

## 📚 Section pédagogique — Après le verdict

### Ce que dit la réalité
Chaque corruption fictive dans le jeu s'inspire d'une **affaire réelle** :

| Personnage du jeu | Affaire réelle | Sanctions |
|-------------------|----------------|-----------|
| Marc Leclerc (paiements illicites) | **Affaire Lafarge** | PDG condamné à 6 ans d'emprisonnement, 1,125M€ d'amende + 4,57M€ de pénalités douanières |
| Jeanne Petit (cadeaux illicites) | **Affaire Airbus** | Plus de 3 milliards d'euros de pénalités, accord avec autorités françaises, britanniques et américaines |
| Sarah Martinez (conflit d'intérêts) | **Cas Kiabi** | Mise en examen, détention provisoire, 1,125M€ d'amende maximum |

### Pourquoi vous vous êtes trompé
Révélation de la vraie signification de chaque photo d'indice — démontrant que les apparences sont trompeuses et qu'un bon auditeur juge sur les faits, pas sur les images.

### Comprendre la corruption
Section explicative sur les 3 types de corruption illustrés dans le jeu :
- Le paiement illicite (commissions)
- Le conflit d'intérêts particulier
- Les cadeaux et invitations prohibés

---

## 🛠️ Stack technique

```
HTML5 / CSS3 / JavaScript Vanilla
Hébergement : Vercel
Images : Imgur CDN
Polices : Google Fonts (Inter, Playfair Display, Space Mono)
```

### Architecture

```
eco-audit/
├── index.html          # Application complète (single-file)
├── metadata.json       # Métadonnées du projet
├── package.json        # Scripts de build
└── dist/
    └── index.html      # Build de production
```

### Fonctionnalités techniques

- **Single Page Application** — navigation sans rechargement via système de templates HTML
- **State management** — gestion d'état JavaScript vanilla (timer, votes, indices révélés)
- **Timer dynamique** — compte à rebours avec pénalités et animations
- **Organigramme interactif** — hiérarchie cliquable avec système de connexions au survol
- **Animations CSS** — transitions, keyframes, effets de survol
- **Responsive design** — adapté mobile et desktop
- **Dossiers confidentiels** — animation d'ouverture avec photos d'indices générées par IA

---

## 🚀 Déploiement

### Prérequis
- Node.js (pour le serveur de développement local)

### Installation locale

```bash
# Cloner le repo
git clone https://github.com/Souf-F/ecoauditv3.git
cd ecoauditv3

# Lancer en local
npm run dev
# → http://localhost:3000
```

### Build de production

```bash
npm run build
# → génère dist/index.html
```

### Déploiement Vercel

1. Connecter le repo GitHub à Vercel
2. **Build Command** : `npm run build`
3. **Output Directory** : `dist`
4. Déploiement automatique à chaque push sur `main`

---

## 📸 Crédits images

Les photos d'indices ont été générées par **intelligence artificielle** (Gemini) dans un style filature/surveillance pour correspondre à l'ambiance du jeu. Chaque image a été conçue pour être suffisamment ambiguë afin de brouiller les pistes entre innocents et coupables.

---

## 👨‍💻 Équipe projet

Serious game conçu et développé dans le cadre d'un projet de fin d'études par :

**Iness · Julien · Ambre · Cindy · Emilie · Francia · Steven · Nadège · Sarah**

Développement web : [**Souf-F**](https://github.com/Souf-F)

---

## ⚖️ Disclaimer

> EcoLogic Déchets SA est une entreprise fictive. Toute ressemblance avec des entreprises ou des personnes réelles est purement fortuite. Les affaires réelles citées (Lafarge, Airbus, Kiabi) sont mentionnées à titre pédagogique uniquement.

---

*© 2025 Souf-F — Développeur Web Full Stack*
