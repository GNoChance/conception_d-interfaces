# Conception d'interfaces — TP1 : Auditer et structurer un parcours

**Figma :** https://www.figma.com/design/neXIsATegJKuWVbO5ts5FC/Conception-d-interfaces

YNOV Bordeaux · B3 · module Conception d'interface (14 h, cours + TP)

## Le TP en bref

L'idée du module : **concevoir avant de décorer**. Avant de travailler les couleurs et les pixels, on vérifie que l'écran est clair : l'effort à réduire, l'action à mettre en avant, l'information à rendre accessible.

Dans ce TP, on audite des écrans existants qui ont des défauts volontaires (D1 à D4). Pour chaque écran :

1. **Identifier la tâche** de l'utilisateur : qu'est-ce qu'il vient faire sur cet écran ?
2. **Relever 3 frictions.** Pour chacune : le problème, le correctif proposé et **la loi ergonomique qui le justifie**. Chaque correctif doit citer au moins une loi.
3. **Lister 3 risques d'accessibilité** (WCAG 2.1 AA) : contraste, labels, couleur seule, focus…
4. **Proposer une version améliorée dans Figma**, annotée directement sur les écrans.

## Les lois utilisées

| Loi | Principe | Question à se poser |
|---|---|---|
| **Fitts** | Une cible est plus rapide à atteindre si elle est grande et proche. Les actions importantes doivent être visibles et faciles à toucher. | Où agir ? |
| **Hick** | Plus il y a de choix en même temps, plus la décision est lente. On regroupe et on montre l'essentiel d'abord. | Que choisir ? |
| **Miller** | La mémoire de travail est limitée. On découpe l'information en petits groupes (*chunking*) et on garde le signal. | Que doit-on garder en tête ? |
| **Gestalt** | L'espace raconte les relations : ce qui est proche paraît lié (proximité), ce qui se ressemble a la même fonction (similarité), un cadre regroupe (clôture). | Qu'est-ce qui va ensemble ? |

## Accessibilité (WCAG 2.1 AA)

Les critères vérifiés sur chaque écran :

- **Contraste** : au moins 4,5:1 pour le texte normal et 3:1 pour les éléments d'interface (icônes, bordures de boutons). Les valeurs ont été mesurées, pas estimées.
- **Pas d'information par la couleur seule** : toujours une icône ou un texte en plus.
- **Labels** : chaque champ et chaque bouton a un nom visible.
- **Clavier** : ordre de tabulation logique et focus visible.
- **Cibles tactiles** assez grandes et espacées (44 px minimum sur mobile).

## Écrans audités

| Écran | Interface | Audit |
|---|---|---|
| D1 | Fiche d'incident (console ops) | [D1.md](D1.md) |
| D2 | Flagify : fiche d'un feature flag (web) | [D2.md](D2.md) |
| D3 | Deploybox : formulaire « Créer un projet » (web) | Figma |
| D4 | PR Radar : revue de pull request (mobile) | [D4.md](D4.md) |

Chaque fichier `.md` suit le même format : la tâche de l'utilisateur, 3 frictions (problème → correctif → loi), puis 3 risques d'accessibilité.

## Dans Figma

Une page par écran, avec la version améliorée. Sur les écrans annotés :

- **Repères rouges** (1, 2, 3) : frictions relevées sur l'écran d'origine.
- **Repères verts** (même numéro) : le correctif correspondant sur la version améliorée.
- **Repères violets** (A1, A2, A3) : risques ou critères d'accessibilité.

## Livrables du TP1

- **Wireframes annotés** : lois + critères AA directement sur les frames (Figma).
- **Cadrage en Markdown** : persona, parcours de 3 à 6 écrans, critères de succès.
- **Dépôt GitHub** : ce README, l'accès formateur et le lien Figma.
