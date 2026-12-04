# Claude Code · Jours 2 et 3 — travaux pratiques

Dépôt de la formation « Claude Code avancé : outiller l'équipe, orchestrer » (Human Coders, Raphaël Léo).
La première journée est dans [HC-Claude-Code](https://github.com/leoweb57/HC-Claude-Code).

## Ce que contient ce dépôt

| Dossier | Contenu |
|---|---|
| `helpdesk/` | L'appli d'exemple, dans l'état de fin de lundi : tests verts, dossier `.claude/` équipé |
| `jour2/tp1-prompts/` | Réécrire un prompt de revue, les consignes à recopier |
| `jour2/tp2-verifier-complet/` | Le skill `/verifier` avec arguments, annexes et script de couverture |
| `jour2/tp3-skills-doc-refacto/` | Un skill de documentation, un skill de refactorisation, huit questions |
| `jour2/tp4-plugin/` | Le plugin de l'équipe et son marketplace |
| `jour2/tp5-mcp/` | Un serveur MCP, ses permissions, son jeton, dans le plugin |
| `jour3/tp1-modeles/` | Comparer trois réglages sur une même tâche |
| `jour3/tp2-pipeline/` | Quatre agents, un skill qui enchaîne, une condition de fin |
| `jour3/tp3-sdk/` | Le relecteur lancé par un script, avec l'Agent SDK |
| `jour3/tp4-ci/` | La revue automatique dans le pipeline d'intégration |
| `jour3/tp5-plan-de-test/` | Le plan de test en artefact |
| `jour3/atelier/` | La fiche pour dessiner le workflow de votre équipe |

Chaque dossier de TP a un `README.md` : le point de départ, ce qu'il faut faire, le critère de réussite, puis « Sur votre projet ».

## Les exemples sont des exemples

Les dossiers `exemple/` contiennent un résultat possible, essayé sur HelpDesk. Ce ne sont ni des corrigés, ni des fichiers à copier tels quels dans vos projets. Un skill, un hook ou un agent ne devine pas vos outils : remplacez les commandes, les chemins et les règles par les vôtres.

Ce qui a été exécuté : les tests de l'appli, les scripts de hooks, le script de couverture, le serveur MCP, la validation du plugin et du marketplace, le skill `/verifier`, le relecteur en TypeScript, et le pipeline `/livrer 482` de bout en bout (sans `/goal`). Ce qui ne l'a pas été est signalé dans le README du TP : les jobs de CI, en particulier.

## Installer

```bash
git clone https://github.com/leoweb57/HC-Claude-Code-Avance.git
cd HC-Claude-Code-Avance/helpdesk
npm install
npm test          # tout passe
npm run dev       # http://localhost:3000
```

Il faut : Node 20 ou plus, Git, Claude Code à jour. Sous Windows : Git for Windows. Pour le TP SDK de mercredi : une clé API Anthropic.

Lancez toujours `claude` depuis `helpdesk/`.

## Vos cas

Les TP se font sur HelpDesk ou sur votre propre code. Sur votre code, gardez le critère de réussite du TP et remplacez le point de départ.

## Licence

Supports de formation. © 2026 Raphaël Léo. Réutilisation libre dans vos équipes ; pas de revente.
