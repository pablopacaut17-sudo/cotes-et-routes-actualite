# Cotes & Routes – archive de l'actualité aéronautique

Archive de l'actualité de l'aviation civile (français et anglais) affichée par la rubrique Actualité de
[Cotes & Routes](https://pablopacaut17-sudo.github.io/cotes-et-routes/#accueil).

- `data/news/AAAA-MM.json` : titres, liens et sources, un fichier par mois ; `data/news/index.json` : index.
- Robots : `.github/workflows/actualite.yml` (actualité du jour, toutes les heures) et
  `.github/workflows/actualite-rattrapage.yml` (rattrapage du passé jusqu'en avril 2010, 200 mois).
- Le site lit les fichiers mois par mois sur raw.githubusercontent.com ; Cotes & Routes recopie l'index et les journaux
  toutes les heures (workflow actualite-sync.yml du dépôt cotes-et-routes).
- Pas d'aviation militaire ni de drones. Seuls les titres et les liens sont gardés (les articles restent chez leurs éditeurs).
