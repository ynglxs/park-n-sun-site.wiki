# Problèmes et solutions

| Date | Problème | Cause | Solution |
|---|---|---|---|
| 2026-10-29 | Envoi des branches vers GitHub bloqué pendant un run OMC `team` | Garde-fou Git d'oh-my-claudecode actif pendant les runs team sans surveillance | Run team fermé pour les étapes séquentielles ; team réservé aux 3 maquettes (accord de Léo) |
| 2026-10-29 | Prettier et html-validate se contredisent (doctype, balises vides) | Le preset `recommended` impose un autre style que Prettier | Ajout du preset `html-validate:prettier` |
| 2026-10-29 | PR enfants (#2, #3, #4) fermées au merge de #1 | Les PR ciblaient `ci/setup`, supprimée au merge au lieu d'être reciblée | Branche recréée au même commit, PR rouvertes et reciblées sur `main`. À l'avenir : recibler les PR enfants sur `main` avant de merger la PR parente |
| 2026-10-29 | Relecture Codex bloquée sans fin | `codex exec` attend une entrée sur stdin quand il n'y a pas de terminal | Lancer `codex exec … </dev/null` |
| 2026-10-29 | Captures pleine page trompeuses (B, C) | Les calques fixes, les images en lazy et la 3D en mode « bouton » (2 cœurs) ne sont pas rendus dans une capture pleine page | Joindre aussi des captures à plusieurs hauteurs de défilement, et de la 3D après clic |
| 2026-10-29 | Texte coupé au zoom (B) | `overflow-x: clip` sur `body` coupait le contenu qui débordait | Grilles en `minmax(0, 1fr)`, retour à la ligne autorisé, plus de clip sur `body` |
