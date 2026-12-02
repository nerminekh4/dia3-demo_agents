# dia3-demo_agents

Fork du projet de cours de [HorHakim](https://github.com/HorHakim/dia3-demo_agents) —
un agent conversationnel construit pas à pas autour d'un LLM, pendant le
Bachelor Data & IA (HETIC).

> Le travail vit sur les branches, pas sur `main`.

## Ma contribution

Branche [`feature/frontend-conversation-history`](../../tree/feature/frontend-conversation-history) :
l'affichage de l'historique de conversation dans l'interface.

Le backend conservait déjà l'historique des échanges, mais rien ne le montrait
à l'écran — chaque réponse apparaissait seule, sans le fil qui l'avait amenée.
J'ai relié les deux : l'interface lit l'historique conservé côté serveur et
restitue la conversation complète.

## Les branches du projet

| Branche | Sujet |
|---|---|
| `feature/requesting_groq_llms` | Interroger un LLM via une requête API |
| `feature/user-interface-for-llm-agent` | Première version de l'interface |
| `feature/frontend-conversation-history` | **Affichage de l'historique** — ma contribution |
| `feature/speech-to-text` | Reconnaissance vocale |
| `feature/manage-images` | Lecture d'images |
| `dev` | Intégration |

## Lancer le projet

```bash
git checkout feature/frontend-conversation-history
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python app.py
```

Le fichier `context.txt` porte la personnalité donnée à l'agent : le modifier
change son rôle sans toucher au code.

## Crédit

Le projet est celui du cours, conçu et écrit par le professeur. Ce dépôt est
mon fork de travail ; seule la branche citée plus haut contient mes commits.
