# olatuak-donnees

Données de la carte d'[Olatuak](https://olatuak.eu) : houle et vent sur le monde entier,
préparées deux fois par jour (après les modèles de 00 h et 12 h UTC) par GitHub Actions.

- `outils/construire_donnees_carte.py` : télécharge les prévisions et produit `swell.json`, `wind.json` et `mask.json`
- `.github/workflows/donnees-carte.yml` : la tâche planifiée, qui publie les fichiers sur la branche `data`

L'appli lit les fichiers sur `https://raw.githubusercontent.com/Dbasaguren/olatuak-donnees/data/`.
Ce dépôt doit donc rester **public**. Il ne contient aucun secret ni le code de l'appli.

Données : [Open-Meteo.com](https://open-meteo.com/) (MFWAM, ECMWF WAM, ECMWF), licence CC BY 4.0.
