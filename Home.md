# Park N' Sun : site web

Nouveau site du skatepark couvert Park N' Sun (La Chaux-de-Fonds). Repo :
[park-n-sun-site](https://github.com/ynglxs/park-n-sun-site).

**Phase en cours :** Phase 1, maquettes (étape 5 : synthèse)

## État actuel
- Mergé : outillage (#1), inventaire et arborescence (#2, `v0.1-inventaire`), analyse
  des skills (#3), 3 directions validées (#4, `v0.2-directions`).
- Mergé aussi : base commune (#5) et les 3 maquettes A, B, C (#6, #7, #8).
- Prochaine étape : synthèse et recommandation (STOP 2).

## Prochaines étapes
1. ~~Mise en place du repo~~
2. ~~Inventaire du contenu~~
3. ~~Analyse des skills frontend-design-pro~~
4. ~~Les 3 directions artistiques (STOP 1)~~
5. ~~Les 3 maquettes~~
6. Synthèse (STOP 2 : choix de l'association), en cours

## Synthèse des maquettes (STOP 2)

Détail : `docs/synthese-maquettes.md` (PR #9). Maquettes : http://192.168.1.70:3000/

| | A : Le damier | B : L'allumage | C : L'atelier |
|---|---|---|---|
| Concept | Clair comme le plan en damier | La page se réchauffe : l'histoire du nom | Planches d'atelier, bowl en 3D |
| Identité | Logo actuel | Logo actuel, nom en lettrage dans l'ouverture | Nouvelle |
| Force | La plus lisible (parents, Ville) | Fait du nom toute l'expérience, la plus légère sur l'accueil | L'identité et l'hommage au bowl les plus forts |
| Risque | Peut paraître sage | Scroll à tester sur vrai téléphone | Nouveau logo, 3D lourde, dimensions du bowl manquantes |
| Poids accueil (390 px) | 243 Ko | 222 Ko | 290 Ko |
| Effort vrai site | Faible | Moyen | Élevé |

**Recommandation :** B comme direction principale, avec la structure de A pour les pages
pratiques et le bowl 3D de C pour l'hommage (sans le nouveau logo de C).

**Structure proposée :** Astro statique, i18n FR/EN/DE natif, îlots à la demande
(état d'ouverture, menu, récit, bowl 3D), horaires et contacts en JSON, pages et events
en Markdown, mis à jour par Léo seul.

## Prévisualiser
- Maquettes : http://192.168.1.70:3000/ (A, B, C ; réseau local ou Tailscale)
- Captures : `npm run screenshots -- <url>` → dossier `screenshots/` (non versionné)

## En attente de Léo
- Email/téléphone de porte-parole : placeholder `[EMAIL/TÉL de Léo]` conservé dans
  `CLAUDE.md` (repo public).
- Lancer `protect-main.sh` (la CI tourne depuis la PR #1).
- Logo rouge (rouge/blanc, rouge/noir) ; photos ou dimensions du bowl.
- Réponses aux questions de `content/arborescence.md`.

## Pages
- [[Journal]]
- [[Décisions]]
- [[Problèmes et solutions|Problèmes-et-solutions]]
- [[Contenu]]
- [[Guide de mise à jour|Guide-de-mise-à-jour]]
