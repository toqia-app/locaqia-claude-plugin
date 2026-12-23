# Plugin Locaqia pour Claude

Dépôt **public** : ne jamais y mettre de clé, de donnée de client ni d'information interne. Il ne contient aucun code d'application (il est dans un autre dépôt).

- `.claude-plugin/` : fiche du plugin et catalogue. `.mcp.json` : seul serveur déclaré, `https://locaqia.fr/api/mcp`.
- `skills/<nom>/SKILL.md` : un savoir-faire par dossier.
- Le plugin reste en lecture seule, sans script ni autre service. Ne rien ajouter qui change cette promesse, écrite dans `README.md`.
- Textes en français simple. Garder `README.md`, `plugin.json` et les skills cohérents entre eux.
- Travailler sur une branche, puis PR vers `main`.
