# AI Debugging Assistant

AI Debugging Assistant est un projet d'outil pédagogique destiné principalement aux développeurs débutants.

L'objectif de l'outil est d'utiliser l'intelligence artificielle pour aider les utilisateurs à comprendre les erreurs rencontrées pendant le développement. Au lieu de fournir uniquement une correction, l'assistant cherchera à expliquer ce qui s'est passé, pourquoi le problème est apparu et comment le diagnostiquer étape par étape.

## Contexte

Ce projet est réalisé dans le cadre de ma formation en développement web avec The Hacking Project.

Cette première étape consiste à définir le concept du produit, ses utilisateurs cibles et ses fonctionnalités principales. Le projet sera ensuite enrichi progressivement avec des maquettes et du code.

## Structure du projet

```text
vibecoding-ia-tool/
├── README.md
└── docs/
    ├── IDEAS.md
    ├── PERSONAS.md
    └── USER_STORIES.md
```

* `IDEAS.md` contient le brainstorming et le choix de l'idée.
* `PERSONAS.md` décrira les principaux profils d'utilisateurs.
* `USER_STORIES.md` décrira les besoins et fonctionnalités essentielles du produit.

## Installation

Pour cloner le projet :

```bash
git clone https://github.com/joana-silva123/vibecoding-ia-tool.git 
```

Puis entrer dans le dossier :

```bash
cd vibecoding-ia-tool
```

## État du projet

Le projet est actuellement dans sa phase de conception.

## Bibliothèque de prompts

Le dossier `prompts/` contient une bibliothèque de prompts réutilisables conçus pour interagir avec un LLM pendant le développement du projet.

Les prompts sont structurés afin de donner au modèle un rôle, le contexte du projet, une consigne claire et le format de réponse attendu.

### Contenu

- `prompt_guide.md` : présente les principes utilisés pour construire un bon prompt et les techniques zero-shot, few-shot et chain-of-thought.
- `html_prompt.txt` : permet de demander à un LLM de générer le squelette HTML de la landing page du projet.
- `rails_prompt.txt` : permet de demander les commandes Rails nécessaires pour créer le backend API du projet.
- `story_prompt.txt` : permet de générer de nouvelles user stories correspondant aux besoins des utilisateurs.

### Utilisation

Pour utiliser un prompt, ouvrir le fichier correspondant dans le dossier `prompts/`, copier son contenu et le transmettre à un LLM.

Les prompts peuvent être modifiés et améliorés progressivement selon les résultats obtenus lors des tests.
