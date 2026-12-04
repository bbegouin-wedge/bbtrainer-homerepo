# 0005 — bbTrainer s'appuie sur le socle commun `stack_automate`

- Statut : acceptée (l'humain, 2026-12-03)
- Date : 2026-12-03
- Jumeau : ADR 0011 du home repo de Gambeta Tactics
  (`03-gamebeta_tactics/gambeta_tactics_homerepo/decisions/0011-le-socle-stack-automate.md`),
  qui porte la décision complète

## Contexte

Le moteur d'automate à pile d'automaton a été porté en Rust par Gambeta Tactics
(`gambeta_automaton`), et vérifié contre des traces produites par le moteur Python. Les deux
projets ont besoin de la même mécanique : un automate journalisé, la session d'une procédure en
cours avec ses échéances, un canal avec rattrapage, la persistance du journal et des
bibliothèques C pour le client. L'humain veut faire converger les deux projets sur un cœur Rust
pur.

## Décision

1. **Un socle commun, `stack_automate`**, dans son propre dépôt, n'appartenant à aucun des deux
   systèmes. Ses crates : `stack_automate` (l'automate), `sa_runtime`, `sa_journal`,
   `sa_channel` et `sa_ffi`. Elles sont publiées dans un registre Cargo privé, et chaque
   système déclare le socle comme composant (`kind: library`) dont son manifeste retient une
   version. Le détail est dans l'ADR 0011 de Gambeta.
2. **Gambeta Tactics mène la création du socle.** Il refond son backend sur ces frontières
   (ses initiatives I71 à I76). **bbTrainer migre ensuite** sur l'architecture obtenue
   (ADR 0006) : il ne développe pas le socle de son côté.
3. **Le socle ne parle d'aucun jeu.** Ce dont bbTrainer a besoin et qui manque aujourd'hui à
   Gambeta est générique, donc construit dans le socle :
   - le journal persistant et la réouverture d'une session ;
   - le rattrapage par `seq` du journal ;
   - l'admission par identité (match et coach connus) ;
   - les demandes adressées à un système extérieur (les fiches d'équipe) ;
   - les versions des règles qui cohabitent.
4. **Les versions des règles.** Un match garde sa version de bout en bout. Les matchs anciens se
   rejouent à l'identique, et les nouveaux prennent la règle nouvelle. La version est fixée dans
   l'événement `Started`, et un aiguillage `(version, étape) → implémentation` la résout, avec
   repli sur la version précédente.

## Discipline associée

Elle s'applique dès maintenant aux évolutions de bbTrainer :

- les faits et les commandes du canal du coach évoluent par ajout ;
- le réducteur reste compatible avec les faits anciens ;
- l'état d'une étape d'une version ancienne reste lisible ;
- le protocole du canal porte une version.

## Conséquences

- Les apports de bbTrainer au socle (journal JSONL d'automaton, rattrapage de
  `bloodbowl/api/channels.py`) servent de référence aux initiatives I73 et I74 de Gambeta.
- `system/components.yaml` déclare `stack_automate` quand bbTrainer en dépend pour la première
  fois (ADR 0006).
