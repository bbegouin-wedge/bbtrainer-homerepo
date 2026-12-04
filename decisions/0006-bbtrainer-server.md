# 0006 — Le serveur de règles devient `bbtrainer_server`, en Rust, sur `stack_automate`

- Statut : acceptée (l'humain, 2026-12-03)
- Date : 2026-12-03
- S'appuie sur : 0005 ; ADR 0011 de Gambeta Tactics

## Contexte

automaton (Python) porte aujourd'hui A1 à A4, A27, A28 et A31 : l'initialisation du match,
l'avant-match, le placement et le coup d'envoi. Les initiatives I3 à I27 vont multiplier le
volume de règles. Le socle commun `stack_automate` (ADR 0005) donne un moteur Rust pur, une
session avec échéances, un journal persistant, un canal avec rattrapage et des bibliothèques C
pour le client Godot. Gambeta Tactics le construit d'abord (ses I71 à I76).

## Décision

1. **Un nouveau composant `bbtrainer_server` (code `BS`)**, en Rust, dans un dépôt à créer. Il
   reprend toutes les responsabilités d'automaton :
   - seul détenteur du journal d'un match, seule source de vérité ;
   - appliquer les règles du jeu, étape par étape ;
   - tirer les dés (suite déterministe par match) ;
   - créer un match à la demande du système de gestion (`POST /games`) ;
   - demander les fiches d'équipe au système de gestion ;
   - pousser demandes, faits et fin de match sur le canal de chaque coach.
2. **Invariant : le canal du coach ne change pas.** Les contrats de ce dépôt
   (`contracts/api/automaton/`, `contracts/events/match/`) font foi, et la bascule ne touche ni
   le client ni la doublure.
3. **Le portage est différentiel.** Les règles de Blood Bowl deviennent un `impl Domain`. Les dés
   d'automaton sont repris à l'identique : blake2b de la graine et du rang, curseur dans le
   contexte. Pour une même graine et les mêmes commandes, le journal de `bbtrainer_server` est
   identique à celui d'automaton.
4. **Plus aucune règle n'est écrite en Python** dès l'acceptation de cet ADR. Les grillings et
   les epics des initiatives (I1 d'abord) avancent. Leur réalisation se fait dans
   `bbtrainer_server`.
5. **Les étapes**, chacune livrable seule. Elles commencent quand Gambeta a livré les crates du
   socle dont elles ont besoin :
   1. le dépôt `bbtrainer_server` est créé sur `stack_automate` et `sa_runtime` (Gambeta I71,
      I72) ;
   2. les étapes livrées sont portées (A1 à A4, A27, A28, A31), avec les tests différentiels
      contre automaton ;
   3. le serveur est branché sur `sa_journal` et `sa_channel` (Gambeta I73, I74), avec
      `POST /games` et le port du système de gestion ;
   4. intégration complète (doublure contre le vrai serveur, dérive des contrats, scénarios de
      bout en bout), puis promotion de la bascule ;
   5. retrait d'automaton : composant retiré du système, dépôt archivé.

## Conséquences

- **`system/`** :
  - on ajoute `bbtrainer_server` et `stack_automate` ;
  - la relation du client et celle du système de gestion passent d'automaton à
    `bbtrainer_server` ;
  - `kreek-references`, monté aujourd'hui dans `../automaton/bloodbowl/data/`, change de point
    de montage ;
  - le code du client est unifié (`BL` dans `components.yaml`, `BT` dans `CLAUDE.md`).
- **L'extracteur de contrats** (`scripts/extractors/automaton_contracts.py`) doit lire le code
  Rust (ADR 0002).
- **Question ouverte : la doublure** (`bb-trainer-testbackend`). Le principe est d'appliquer la
  même logique aux deux projets, en évaluant une session Blood Bowl embarquée dans le client par
  `sa_ffi`, comme `libgambeta_salle`. La décision fera l'objet d'un ADR ultérieur.
- **I1 attend l'étape 2** pour être réalisée.
