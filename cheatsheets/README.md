# Fiches

Source : le HTML (A4 paysage, à imprimer depuis le navigateur). Markdown généré à côté, PDF par `make cheatsheets`.
Règles de rédaction : `CLAUDE.md`.

| Catégorie | Fiche | Contenu |
|---|---|---|
| **nvim-base** : vim natif, sans config | [nvim-essentiel](nvim-base/nvim-essentiel.md) | grammaire, mouvements, édition, registres, fenêtres |
| | [nvim-presse-papier](nvim-base/nvim-presse-papier.md) | registres, presse-papier système (macOS, Ubuntu) |
| | [nvim-remplacer](nvim-base/nvim-remplacer.md) | remplacer un mot à plusieurs endroits : LSP, `cgn` + `.`, `:%s`, grug-far |
| | [nvim-sauts](nvim-base/nvim-sauts.md) | revenir où on était : sauts, modifications, marques, `gd` + `C-o`, dernière recherche |
| **nvim-ide** : ma config | [nvim-ide](nvim-ide/nvim-ide.md) | LSP, complétion, formatage, git, diff, débogage, tests, markdown, Claude |
| | [nvim-mes-raccourcis](nvim-ide/nvim-mes-raccourcis.md) | mes raccourcis face aux défauts de nvim |
| | [nvim-entretien](nvim-ide/nvim-entretien.md) | mises à jour, après un `git pull`, ajouter un langage, réparer |
| **nvim-snacks** : plugin snacks | [snacks-recherche](nvim-snacks/snacks-recherche.md) | recherche floue, listes, lazygit, GitHub |
| | [snacks-explorateur](nvim-snacks/snacks-explorateur.md) | explorateur de fichiers |
| **herdr** : multiplexeur | [herdr-essentiel](herdr/herdr-essentiel.md) | projets, onglets claude / nvim / git / term, agents |
| **claude** : Claude Code | [claude-sandbox](claude/claude-sandbox.md) | Claude dans une microVM (sbx), lien avec nvim, installation |

Philosophie de l'ensemble (Ghostty, herdr, nvim, lazygit, Claude) : [`docs/ide.md`](../docs/ide.md).
