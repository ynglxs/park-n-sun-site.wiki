# Décisions

Une section par choix structurant, la plus récente en haut.

## 2026-10-29 : Arbitrages de design sur les maquettes
- **A, îlots encre sombres :** gardés. Ce sont 3 accents ponctuels dans une page claire,
  pas l'esthétique « tout en noir » que l'interdit visait (Codex l'avait signalé).
- **C, photo d'accueil avec graffiti (IMG_9630) :** gardée. C'est le vrai lieu, et
  c'est la photo de l'ancien site.
- **C, fond bouleau + Literata :** gardé. L'acier bleui, le titrage étroit et la
  grammaire du plan d'atelier lui donnent sa propre identité.
- **Captures des PR :** publiées sur la branche orpheline `docs/captures` (à ne pas
  merger), car `screenshots/` est ignoré par Git.

## 2026-10-29 : Les 3 directions des maquettes (STOP 1 validé)
- **Contexte :** 3 maquettes à faire, d'ambition croissante, pour que l'association choisisse.
- **Options retenues** (détail dans `docs/directions.md`) :
  - **A, Le damier** : clair comme le plan en damier de La Chaux-de-Fonds ; logo actuel,
    papier, encre et rouge ; Archivo et Atkinson Hyperlegible Next.
  - **B, L'allumage** : la page se réchauffe au scroll, du froid d'avant à la
    lampe-soleil ; lettrage du logo retravaillé ; Bricolage Grotesque et Figtree.
  - **C, L'atelier** : planches d'atelier et bowl en bois parcouru en 3D ; nouvelle
    identité (bouleau, acier bleui, lampe au sodium) ; Big Shoulders Display, Literata,
    Spline Sans Mono.
- **Choix :** feu vert de Léo pour les 3 directions.
- **Raison :** les 3 directions diffèrent sur 7 axes, et l'ambition suit l'idée locale
  (clarté, récit, matière).
- **En attente :** fichier du logo rouge (le rouge de A et B est provisoire), photos ou
  dimensions du bowl.

## 2026-10-29 : Pack frontend-design-pro non versionné
- **Contexte :** le pack fait 11 Mo et 638 fichiers (dépôt complet avec son propre
  `CLAUDE.md`, hooks et scripts).
- **Options :** versionner le pack ; ne versionner que `skills-lock.json`.
- **Choix :** `skills-lock.json` épinglé au commit audité `8ff612f`, pack ignoré
  (`.claude/skills/`). Réinstallation : voir `docs/skills-analyse.md`.
- **Raison :** repo léger, version reproductible et identique à celle relue.

## 2026-10-29 : Images de l'ancien site copiées en local
- **Choix :** images et logo téléchargés, redimensionnés en WebP dans `mockups/shared/img/`.
- **Raison :** l'ancien site est en HTTP (contenu mixte), lent, et peut disparaître ;
  le poids des pages devient mesurable.

## 2026-10-29 : Email de porte-parole non publié
- **Choix :** le placeholder `[EMAIL/TÉL de Léo]` reste dans `CLAUDE.md`.
- **Raison :** le repo est public ; à remplacer plus tard, idéalement par une adresse
  de l'association.

## 2026-10-28 : Cadre du projet
- **Contexte :** refonte complète du site park-n-sun.ch, maintenu ensuite par Léo seul.
- **Choix :** site statique Astro (FR/EN/DE) chez l'hébergeur actuel ; repo GitHub
  `park-n-sun-site` sur le compte GitHub de Léo ; agents Claude Code + oh-my-claudecode dans le conteneur agents de
  bunker ; relecture Codex sur chaque PR ; CI lint + tests unitaires ; suivi dans ce wiki.
- **Raison :** simple à héberger et à mettre à jour, versionné, relu par une 2e IA.
