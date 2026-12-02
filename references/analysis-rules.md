# Règles d'analyse et de preuve

## Unités d'analyse

Analyse les éléments dans cet ordre :

1. **Processus** : ce que l'entreprise fait aujourd'hui.
2. **Friction** : ce qui rend ce processus lent, coûteux, fragile ou insatisfaisant.
3. **Impact** : la conséquence de cette friction.
4. **Objectif** : le résultat recherché par l'entreprise.
5. **Contrainte** : ce qui limite une solution possible.
6. **Preuve** : la déclaration ou la donnée qui soutient le constat.

Un problème utile à la proposition relie au minimum un processus, une friction et une preuve. Son impact peut rester inconnu et devenir une question de R2.

## Statuts

- **Confirmé** : déclaré explicitement par l'interlocuteur de l'entreprise.
- **Déduit** : interprétation plausible issue de plusieurs éléments, à confirmer.
- **Inconnu** : information nécessaire absente de l'appel.
- **Contradictoire** : déclarations incompatibles ou évolution non clarifiée pendant l'appel.
- **Proposé par le vendeur** : idée venant du vendeur, pas encore validée par l'entreprise.

## Niveaux de confiance

- **Élevé** : déclaration claire, répétée ou chiffrée, sans contradiction.
- **Moyen** : déclaration claire mais partielle, ou reformulation acceptée sans détail.
- **Faible** : déduction, formulation ambiguë ou information venant surtout du vendeur.

## Attribution des paroles

Les transcriptions automatiques peuvent mal attribuer certaines phrases. Lorsqu'une attribution semble incohérente avec le contexte :

- ne la corrige pas silencieusement ;
- marque l'attribution comme incertaine ;
- appuie la conclusion sur le sens global de l'échange ;
- évite de qualifier le point de confirmé si cette ambiguïté change l'analyse.

## Calculs

Tu peux calculer une valeur dérivée seulement à partir de chiffres présents dans l'appel. Affiche la formule et distingue :

- chiffre déclaré ;
- estimation calculée ;
- donnée encore nécessaire.

Exemple : « 1 h à 1 h 30 par jour » peut devenir « environ 5 à 7 h 30 par semaine sur une base de cinq jours », avec la formule visible. Ne convertis pas ce temps en euros sans taux horaire fourni.

## Directions de solution

Une direction de solution doit préciser :

- le problème confirmé auquel elle répond ;
- l'effet attendu ;
- les informations restant à obtenir ;
- le principal risque ou prérequis.

Évite les architectures techniques détaillées avant la validation du besoin. Le but du R1 Analyzer est de préparer la décision, pas de finaliser le produit.

## Correspondance problème → réponse

Pour chaque problème confirmé qui mérite d'apparaître dans la proposition :

1. conserve une citation courte et représentative ;
2. explique la conséquence opérationnelle sans exagérer ;
3. propose une réponse concrète, formulée comme une hypothèse à valider ;
4. précise ce que l'IA peut préparer et ce qui doit rester sous contrôle humain ;
5. indique les prérequis, risques, questions de validation et indicateurs observables.

Codex, Claude Code ou un autre outil peuvent servir à construire la réponse, mais leur nom n'est pas le bénéfice commercial. Pars du processus. Choisis la mécanique la plus simple qui traite la friction : rappel, vue de suivi, workflow, automatisation ou agent seulement si l'autonomie est utile et maîtrisable.

Exemple : « J'ai du mal à suivre mes prospects » peut orienter vers un suivi centralisé avec statuts, prochaines actions et rappels. Un agent WhatsApp n'est pertinent que si WhatsApp est un canal réellement utilisé, si les règles de consentement sont compatibles et si le niveau d'autonomie est validé. Sinon, garde cette idée parmi les options à étudier.

Si aucune réponse ne peut être proposée sans hypothèses majeures, écris « investigation requise » et transforme les inconnues en questions de R2.
