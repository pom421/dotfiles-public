# Sauts nvim

*v1 · 2026-11-28* — Page 1/1 · `C-x` = Ctrl+x · `⏎` = Entrée

---

**nvim · revenir où on était**

## Liste des sauts

| Touche | Action |
|---|---|
| `C-o` `C-i` | saut précédent · suivant |
| ``` `` ``` | va-et-vient avec l'endroit d'avant le dernier saut |
| `:jumps` | voir la liste |

### Comptent comme sauts

- `gg` `G` `42G` · `H` `M` `L`
- `/` `?` `n` `N` `*` `#` · `%` `{` `}`
- `gd` `grr`…, les marques, un autre fichier

### Ne comptent pas

`j` `k` `w` `b` `f` `5j`… : petits déplacements

On retient **l'endroit d'où l'on part** : `gg` `5j` `20G` puis `C-o` → ligne 6, pas 1

Garder un endroit sans sauter : `ma`, y revenir : `` `a ``

## Lire le code, revenir

| Touche | Action |
|---|---|
| `gd` | définition du symbole (LSP), même dans un autre fichier |
| `grt` | définition de son type |
| `grr` | tous ses usages (liste) |
| `K` | sa doc, sans bouger |
| `C-o` | retour, fichier compris |

```
formatDate(today)
   ↑ gd → utils.ts
     lire… C-o → retour
```

Plusieurs définitions : liste snacks avec aperçu. Sans LSP : 1re occurrence dans la fonction.

## Liste des modifications

| Touche | Action |
|---|---|
| `g;` `g,` | modification précédente · suivante |
| `` `. `` | dernière modification |
| `gi` | reprendre l'insertion où on l'a quittée |
| `:changes` | voir la liste |

## Annuler déplace le curseur

- `u` `C-r` mettent le curseur au début de la modification annulée, même hors écran : on voit ce qui change
- Revenir où l'on était : `C-o` ou ``` `` ```

## Marques

| Touche | Action |
|---|---|
| `ma` | poser `a` (ce fichier) |
| `mA` | majuscule : marque globale, rouvre son fichier |
| `` `a `` `'a` | y aller : position · ligne |
| `:marks` | lister · `:delm a` supprimer |

### Posées par nvim

| Touche | Action |
|---|---|
| `` `" `` | position à la dernière fermeture |
| `` `[ `` `` `] `` | début · fin du dernier collage ou changement (`[` `]` pénibles en AZERTY Mac) |
| `` `< `` `` `> `` | début · fin de la dernière sélection |
| `gv` | resélectionner la dernière sélection |

## Dernière recherche

Gardée dans le registre `/` même quand le surlignage est effacé (`␣nh`)

| Touche | Action |
|---|---|
| `:echo @/` | la voir |
| `n` | la relancer (le surlignage revient) |
| `/` `↑` | historique des recherches |
| `:let @/ = ''` | l'effacer : `n` `gn` `:s//` → erreur `E35` ; rarement utile |
