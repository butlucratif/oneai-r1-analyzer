# OneAI R1 Analyzer

Skill pour Codex et Claude Code qui transforme une transcription de rendez-vous R1 en analyse factuelle et en brief structuré pour le R2 et une proposition commerciale.

## Principe

Le skill ne devine pas les problèmes de l'entreprise. Il distingue les faits, les déductions et les inconnues, rattache chaque problème à une preuve et signale les informations à obtenir avant de concevoir une solution.

## Utilisation simple

Après installation, lance une nouvelle session, colle la transcription et écris simplement :

```text
Analyse ce R1.
```

Le skill est configuré pour se déclencher automatiquement. Tu peux aussi écrire « Analyse cet appel » ou indiquer le chemin du fichier contenant la transcription.

Si l'agent ne sélectionne pas automatiquement le skill, utilise la commande explicite :

```text
Utilise $oneai-r1-analyzer pour analyser cette transcription.
```

## Installation

Avec un agent capable d'installer un skill depuis GitHub, fournis simplement l'URL de ce dépôt et demande de l'installer pour ton utilisateur.

Installation manuelle : copie ce dossier complet dans l'un des emplacements suivants, puis redémarre la session de l'agent.

- Codex : `~/.agents/skills/oneai-r1-analyzer/`
- Claude Code : `~/.claude/skills/oneai-r1-analyzer/`

## Confidentialité

Les transcriptions peuvent contenir des données personnelles et commerciales sensibles. Ne les ajoute pas au dépôt. Utilise des exemples anonymisés et vérifie les règles de confidentialité de l'environnement dans lequel le skill est exécuté.
