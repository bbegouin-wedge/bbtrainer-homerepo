# 0004 — Retrait de la software factory

- Statut : acceptée (l'humain, 2026-12-03)
- Date : 2026-12-03
- Modifie : 0003

## Contexte

L'ADR 0003 fixe le processus multi-dépôts et en confie la conduite à la software factory
(« l'usine », wedge-factory). L'usine menait chaque initiative sur une branche `flux/I<n>`,
commitait les étapes validées et réalisait les tickets de la colonne `6-prete/` des composants.

L'usine a évolué depuis et ne s'applique plus telle quelle. Gambeta Tactics, construit sur le
même modèle, l'a retirée le 2026-11-21 (son ADR 0004).

Plusieurs éléments dépendent encore d'elle :

- les `.factory.toml` d'automaton et de bloodbowltrainer ;
- `factory test-quality` dans le Makefile d'automaton, et les cibles de l'usine dans celui de
  bloodbowltrainer ;
- la branche `flux/A5` d'automaton, qui porte les réponses aux Q3 et Q4 du grilling repris par I1 ;
- la colonne `6-prete/` de bloodbowltrainer (B7) ;
- les règles du `CLAUDE.md` de ce dépôt et `initiatives/README.md`.

## Décision

**L'usine est retirée.** Les initiatives sont menées à la main, par l'humain et l'assistant.
Plus aucun dépôt ne dépend d'elle : ni configuration, ni porte, ni outil, ni règle de flux.

**Ce qui reste de l'ADR 0003** :

- toute initiative naît ici ;
- les quatre niveaux : initiative, epic projet, epic composant, ticket ;
- les colonnes : backlog, grilling, maquettes, epics, réalisation, livrée, abandonnée ;
- la projection et ses relectures ;
- les contrats fixés avant le code ;
- les responsabilités figées des composants ;
- l'intégration et la promotion par manifeste candidat ;
- la validation humaine de chaque livrable.

**Ce qui tombe** :

- la conduite par l'usine et ses branches `flux/I<n>` ;
- les commits faits par sa gestion de configuration ;
- la colonne `6-prete/` des composants ;
- les portes propres à l'usine (porte rouge `test-files`, `test-quality` par `factory`) ;
- les fichiers `.factory.toml`.

**Le travail à la main** :

- une branche `I<n>-<slug>` dans ce dépôt, et une branche `I<n>-E<k>-<CODE>` par epic composant
  dans chaque composant ;
- on commite et on pousse sur demande de l'humain, ou par délégation explicite pour une
  initiative ;
- on fusionne dans `main` après `make check` ;
- on promeut par `ci/integrate --promote`, sur validation.

## Conséquences

- Le kanban des composants se réduit à `5-tickets/` (epics composant reçus et leurs tickets) et
  `7-livree/`. B7 revient dans `5-tickets/`. Le kanban de la doublure (`kanban/`, hors format)
  passe au même format.
- I1 : on reporte dans `grilling.md` les réponses aux Q3 et Q4 de `flux/A5`, puis on supprime
  la branche.
- À mettre à jour dans ce dépôt : `CLAUDE.md` (« L'ordre du flux », « Règles ») et
  `initiatives/README.md`.
- Dans les composants, chaque retrait est demandé au dépôt concerné : `.factory.toml`, les
  cibles et les portes de l'usine dans les Makefile.
