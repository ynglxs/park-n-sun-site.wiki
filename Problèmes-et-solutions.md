# Problèmes et solutions

| Date | Problème | Cause | Solution |
|---|---|---|---|
| 2026-10-29 | Envoi des branches vers GitHub bloqué pendant un run OMC `team` | Garde-fou Git d'oh-my-claudecode actif pendant les runs team sans surveillance | Run team fermé pour les étapes séquentielles ; team réservé aux 3 maquettes (accord de Léo) |
| 2026-10-29 | Prettier et html-validate se contredisent (doctype, balises vides) | Le preset `recommended` impose un autre style que Prettier | Ajout du preset `html-validate:prettier` |
