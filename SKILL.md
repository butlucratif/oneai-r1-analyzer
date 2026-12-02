---
name: oneai-r1-analyzer
description: Analyse une transcription de rendez-vous R1 OneAI pour reconstruire les processus de l'entreprise, isoler les problèmes réellement exprimés, qualifier leurs impacts et préparer un brief factuel pour le R2 et une proposition commerciale. Se déclenche notamment quand l'utilisateur dit « analyse ce R1 », « analyse cet appel », « voici la transcription » ou fournit des notes de rendez-vous de découverte. Ne pas utiliser pour inventer une solution avant la découverte.
---

# OneAI R1 Analyzer

Analyse le rendez-vous sans plaquer de problème ou de solution prédéfinis. Un R1 peut être désordonné, changer de sujet et contenir des conseils du vendeur : lis la totalité avant de conclure.

L'utilisateur n'a pas besoin de connaître le nom technique du skill. Une demande naturelle comme « Analyse ce R1 » accompagnée d'une transcription suffit.

## Données d'entrée

Accepte une transcription brute, même imparfaite. Les informations sur l'entreprise, l'interlocuteur et le contexte sont facultatives. Si la transcription suffit pour produire une analyse utile, n'interromps pas le travail pour demander des métadonnées.

Avant toute analyse publique ou partageable, masque les e-mails, numéros, liens de réunion et autres données personnelles qui ne sont pas nécessaires.

## Méthode

1. Identifie les intervenants et distingue les déclarations de l'entreprise des propositions, reformulations ou conseils du vendeur.
2. Reconstruis les processus actuels décrits dans l'appel : déclencheur, étapes, outils, personnes, volumes, fréquence et résultat attendu.
3. Isole les difficultés explicitement exprimées et rattache chacune à son processus.
4. Relève les conséquences mentionnées : temps, argent, qualité, capacité, risque, frustration ou opportunités perdues.
5. Sépare strictement les faits confirmés, les déductions raisonnables, les inconnues et les contradictions.
6. Repère les objectifs, contraintes, objections, critères de décision, préférences commerciales et engagements pris.
7. Pour chaque problème confirmé significatif, construis une correspondance explicite : parole du prospect → problème compris → réponse proposée → manière de vérifier. La réponse reste une hypothèse tant qu'elle n'a pas été validée.
8. Propose uniquement des directions de solution à explorer. Choisis la réponse la plus simple qui traite la friction ; ne force pas un agent, un canal ou une technologie parce qu'ils sont disponibles.
9. Prépare les questions prioritaires du R2 et le brief de transmission au Proposal Builder.

Lis [references/analysis-rules.md](references/analysis-rules.md) pour les règles de preuve et [references/output-contract.md](references/output-contract.md) pour le format exact de sortie. Utilise [references/anonymized-example.md](references/anonymized-example.md) uniquement pour comprendre le niveau de preuve attendu, jamais comme liste de problèmes à rechercher.

## Règles non négociables

- Ne transforme pas une question du vendeur en besoin du prospect.
- Ne transforme pas une idée évoquée en décision prise.
- N'invente aucun chiffre, budget, volume, ROI ou urgence.
- Ne confonds pas le problème commercial de l'entreprise avec celui de ses propres clients.
- Une répétition ou une insistance peut augmenter l'importance d'un sujet, mais ne remplace pas une preuve.
- Cite un horodatage ou un extrait court pour chaque constat important lorsque la transcription le permet.
- Signale les éléments manquants au lieu de les compléter.
- Si l'appel ne révèle aucun problème suffisamment clair, dis-le et prépare les questions nécessaires pour poursuivre la découverte.

## Sortie

Rends toujours, dans cet ordre :

1. **Synthèse du R1** — cinq à dix lignes compréhensibles par le membre.
2. **Processus actuels** — étapes et outils réellement décrits.
3. **Problèmes confirmés** — problème, preuve, impact, importance et niveau de confiance.
4. **Impacts et chiffres** — uniquement les valeurs présentes dans l'appel, avec les calculs explicités.
5. **Objectifs, contraintes et objections**.
6. **Inconnues et contradictions**.
7. **Questions prioritaires pour le R2** — limitées aux informations qui changeraient la solution, le périmètre ou le prix.
8. **Problèmes → réponses proposées** — chaque correspondance commence par une citation courte du prospect et finit par des critères de validation.
9. **Directions de solution à valider** — sobres, reliées aux preuves et accompagnées de leurs risques.
10. **Brief Proposal Builder** — bloc YAML conforme au contrat de sortie.

Adapte la longueur à la richesse de l'appel. Une analyse courte et certaine vaut mieux qu'un rapport long rempli d'hypothèses.
