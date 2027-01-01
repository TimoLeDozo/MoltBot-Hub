<picture><source media="(prefers-color-scheme: dark)" srcset="assets/banniere-sombre.svg"><img src="assets/banniere-clair.svg" alt="MoltBot Hub. Une IA écrit, une autre vérifie, une personne décide." width="100%"></picture>

# MoltBot Hub

MoltBot Hub montre aux équipes IA comment répartir le travail entre modèles et garder la décision de déployer entre des mains humaines.

Six scripts planifiés appelaient directement un fournisseur. Leurs appels échappaient au journal. Depuis, chaque appel passe par le routeur qui enregistre coût, latence et échec.

## Qui fait quoi

Le pilote transforme la demande en brief écrit. L’exécutant travaille dans une copie jetable et remet le résultat avec les preuves qui permettent de le contrôler. Un autre moteur juge le travail. Le brief et la réponse restent dans des fichiers. Le relais survit à la fermeture de la session.

```mermaid
flowchart TD
    T["Tim formule le besoin"] --> P["Le pilote rédige le brief"]
    P --> E["Exécution en atelier"]
    P --> L["Tri ou extraction en local"]
    P --> O["Second avis"]
    E --> J["Relecture indépendante des preuves"]
    L --> J
    O --> J
    J --> P
    P -->|Geste irréversible| H["Décision humaine"]
```

Les modèles locaux Qwen et Gemma traitent les lots de tri, les extractions et les données privées. Gemini intervient pour un second avis, notamment sur une image ou une recherche longue. Hermes transmet les alertes et les questions courtes à l’opérateur. 

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/relecture-sombre.svg"><img src="assets/relecture-clair.svg" alt="48 % des tickets sont bons au premier essai, 92 % après relecture et reprises par une autre IA." width="100%"></picture>

<sub>Tickets de mon atelier du 18 décembre au 1er janvier : 57 bons sur 118 au premier essai, 121 complets sur 131 à la fin.</sub>

## Comment un appel trouve son modèle

Le routeur tente le modèle local en premier. Si ce modèle est indisponible ou plafonné, il essaie un fournisseur rapide. Un échec mesuré ouvre le palier du second fournisseur. Le dernier palier exige une demande explicite de l’appelant. Chaque passage laisse une trace de latence, de coût, d’échec et de quota. 

Pour attribuer une capacité, le banc oppose le modèle en place à un candidat sur une tâche tirée de l’usage. Le candidat doit obtenir un meilleur score pour prendre la place. Sur une tâche de doctrine interne, le modèle 3B a battu le 7B. Le fichier de capacités décrit le matériel disponible. Le moteur indique quels modèles sont réellement chargés.

## Essayer la règle de choix

Le banc public extrait de l’installation contient un test de routage utilisable avec Python et pytest. Il simule des modèles à égalité en code et vérifie que le plus rapide gagne. En classement, si le seul modèle assez précis déborde sur le processeur, le résultat attendu est `cloud`. Aucun appel à un fournisseur n’est nécessaire.

```sh
git clone https://github.com/TimoLeDozo/local-llm-bench
cd local-llm-bench
python -m pytest -q tests/test_bench.py::test_choose_local_first_cloud_on_measured_failure
```

## Comment l’équipe vérifie le système

| Question d’exploitation | Preuve attendue |
|---|---|
| Le modèle en place gagne-t-il encore ? | Le banc rejoue les tâches et signale tout candidat qui le dépasse. |
| Les agents retrouvent-ils la documentation utile ? | Avant fusion, le test de recherche vérifie ses seuils de rappel et de précision. |
| Un besoin en français mène-t-il au bon outil ? | Des requêtes étalons vérifient le rang du résultat attendu dans l’index. |
| La tâche planifiée a-t-elle produit un résultat ? | Un registre conserve la preuve d’exécution indépendamment du code de retour. |
| Le coût reste-t-il dans le budget ? | Le journal rapproche chaque appel de son palier et des plafonds d’usage. |

Le nombre de compétences actives et de serveurs MCP est plafonné. Une compétence jamais appelée en trente jours redescend dans le classement. Une compétence demandée deux fois remonte. 

## Où la chaîne s’arrête

Chaque décision porte des options, une recommandation et une échéance. Si Tim tranche, la décision appliquée reçoit un reçu. À l’échéance, seul un choix réversible peut recevoir sa valeur par défaut. Un message à envoyer ou une mise en production attend la validation humaine. Le journal garde la décision pour la relecture suivante.

Une sentinelle inspecte les documents externes avant qu’ils entrent dans une invite. Si elle échoue, le contenu part en quarantaine. Les agents disposent de droits minimaux et d’un périmètre d’écriture explicite. Un échec d’authentification rejoint une file avec un responsable. Si le coupe-circuit ne peut pas lire son propre état, le traitement s’arrête.

Un flux entrant a un seul consommateur. Des lecteurs concurrents se prenaient les messages. Les dépendances tierces passent par le sas d’Infrastructure avant leur admission. Les images sont épinglées par empreinte.

## Limites et travail en cours

Le journal public relie les incidents aux décisions. Les accès, la configuration et les invites système restent privés. Dernier relevé le <!-- mesure:maj -->31/12/2026<!-- /mesure -->.

Les prochains contrôles doivent mesurer ensemble le coût par tâche et la qualité de sa réponse, puis exercer chaque palier de repli. La revue de la mémoire partagée doit écarter les entrées devenues inutiles.

[Lire les incidents dans le journal](JOURNAL.md) · [Examiner le sas d’entrée dans Infrastructure](https://github.com/TimoLeDozo/Infrastructure)

---

Par [Timothé Cagin](https://github.com/TimoLeDozo) · [ICARUS](https://icarus-ia.fr)
