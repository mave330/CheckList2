# ✈️ NAP Checklist — FLT OPS

**Checklist procédure NAP équipage** — Progressive Web App iOS/Android  
Style ECAM Airbus · Typographie cockpit · Usage professionnel

---

## Aperçu

Application web de checklist pour la gestion des procédures de repos (NAP) en vol long-courrier. Conçue pour une utilisation sur iPhone/iPad en cockpit : interface sombre, lisible, et tactile.

### Sections couvertes

| # | Section | Items |
|---|---------|-------|
| 01 | **AVANT NAP** | Durée, responsabilités, réveil, HP, phases critiques, interruptions |
| 02 | **APRÈS NAP** | Réveil cognitif, fréquence active, CPDLC, cross-check PF/PM |
| 03 | **PERTE DE COMMUNICATION — ACTIONS** | Appel blind, fréquences, CPDLC/ACARS, SQK 7600 |

---

## Installation sur iPhone (PWA)

1. Ouvrir l'URL dans **Safari**
2. Appuyer sur **Partager** → **Sur l'écran d'accueil**
3. L'app s'installe comme une app native, en plein écran

> ⚠️ L'installation PWA requiert Safari sur iOS. Chrome iOS ne supporte pas l'ajout à l'écran d'accueil.

---

## Utilisation

- **Cocher** un item : appuyer dessus (seul l'item actif est disponible)
- **Progression** séquentielle obligatoire — comme une checklist cockpit réelle
- **Reset** : bouton en bas de page
- **Horloge UTC** affichée en temps réel

---

## Design

- Palette : fond `#0a0a0a`, ambre `#e8a020` (actif), vert `#00d46a` (validé)
- Typographies : [Orbitron](https://fonts.google.com/specimen/Orbitron) + [Share Tech Mono](https://fonts.google.com/specimen/Share+Tech+Mono)
- Overlay scanlines ECAM
- Optimisé `safe-area` iOS (encoche, Dynamic Island)

---

## Fichiers

```
├── index.html      # Application principale
├── manifest.json   # PWA manifest
├── icon.svg        # Icône adaptative (any / maskable)
└── README.md
```

---

## Déploiement GitHub Pages

```bash
# Settings → Pages → Branch: main → / (root) → Save
# Disponible sur : https://<username>.github.io/<repo>/
```

---

*Usage interne — Document non contractuel — FLT OPS REV 1.0*
