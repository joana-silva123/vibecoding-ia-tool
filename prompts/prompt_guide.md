# Guide pour créer de bons prompts

Un bon prompt doit donner suffisamment d'informations au modèle pour qu'il comprenne clairement la tâche et le résultat attendu. Pour structurer mes prompts, je peux utiliser quatre éléments principaux : le rôle, le contexte, la consigne et le format.

## Structure d'un prompt

### Rôle

Le rôle indique au modèle la perspective ou le type d'expertise à adopter.

Exemple : « Tu es un développeur web spécialisé en HTML5. »

### Contexte

Le contexte donne les informations nécessaires pour comprendre la situation, le projet ou le problème.

Exemple : « Je développe un assistant de debugging destiné aux développeurs débutants. »

### Consigne

La consigne décrit précisément la tâche à réaliser. Elle doit être claire et éviter autant que possible les ambiguïtés.

Exemple : « Crée le squelette HTML d'une landing page présentant cet outil. »

### Format

Le format précise comment la réponse doit être retournée : code uniquement, liste, JSON, tableau, texte structuré, etc.

Exemple : « Retourne uniquement le code HTML, sans explication supplémentaire. »

## Techniques de prompting

### Zero-shot

Le zero-shot consiste à demander directement une tâche au modèle sans lui fournir d'exemple. Le modèle doit comprendre ce qu'il doit produire uniquement à partir des instructions données.

### Few-shot

Le few-shot consiste à fournir quelques exemples avant de demander au modèle de réaliser une nouvelle tâche. Les exemples permettent de mieux montrer la structure, le style ou le type de réponse attendu.

### Chain-of-thought

Le chain-of-thought consiste à décomposer un problème complexe en plusieurs étapes de raisonnement avant d'arriver à la réponse finale. Cette approche peut être utile pour structurer l'analyse et éviter de passer directement à une conclusion.
