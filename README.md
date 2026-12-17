# Plugin okr de l'AIOS

Les OKR. Tes trois cibles de l'année, sous les yeux de l'agent dans AGENTS.md, et tes objectifs et résultats clés du trimestre dans un seul fichier, avec une skill pour les poser, les suivre chaque semaine et faire le bilan du trimestre.

C'est un plugin du socle de l'AIOS ([thomrichard/aios-V2](https://github.com/thomrichard/aios-V2)). Il ne se télécharge que si tu le branches : dans ton AIOS, dis à ton agent « branche le plugin okr ». Il lit le catalogue du socle (`plugins/catalogue.json`), pose ce dépôt dans `plugins/okr/` avec `python3 systeme/scripts/plugins.py telecharger okr`, puis suit [PLUGIN.md](PLUGIN.md).

Une version = un tag (`v1.0.0`). Ce README et `.gitattributes` ne partent pas dans l'archive.
