# Park N' Sun : site web

Nouveau site du skatepark couvert Park N' Sun (La Chaux-de-Fonds). Repo :
[park-n-sun-site](https://github.com/ynglxs/park-n-sun-site).

**Phase en cours :** Phase 1, maquettes (étape 0, mise en place du repo, PR `ci/setup`)

## État actuel
- Outils en place sur la branche `ci/setup` : lint (html-validate, stylelint, eslint,
  prettier), tests Vitest, CI GitHub Actions, captures Playwright (`npm run screenshots`).
- En cours en parallèle : inventaire du contenu de l'ancien site (branche `content/inventaire`).

## Prochaines étapes
1. Mise en place du repo → en relecture (PR `ci/setup`)
2. Inventaire du contenu de l'ancien site
3. Analyse des skills frontend-design-pro
4. Les 3 directions artistiques (STOP 1 : feu vert de Léo)
5. Les 3 maquettes
6. Synthèse (STOP 2 : choix de l'association)

## Prévisualiser
- Maquettes : http://192.168.1.70:3000 (réseau local ou Tailscale)
- Captures : `npm run screenshots -- <url>` → dossier `screenshots/` (non versionné)

## En attente de Léo
- Email/téléphone de porte-parole : placeholder `[EMAIL/TÉL de Léo]` conservé dans
  `CLAUDE.md` (repo public).
- Après la première CI verte : lancer `protect-main.sh`.

## Pages
- [[Journal]]
- [[Décisions]]
- [[Problèmes et solutions|Problèmes-et-solutions]]
- [[Contenu]]
- [[Guide de mise à jour|Guide-de-mise-à-jour]]
