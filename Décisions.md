# Décisions

Une section par choix structurant, la plus récente en haut.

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
