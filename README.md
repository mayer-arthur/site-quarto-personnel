# Site Quarto personnel — Arthur Mayer

Ce site présente les travaux du cours STT-6230, automne 2026, à l’Université Laval. Il réunit les quatorze semaines du portfolio, les défis, le bilan final et le projet d’équipe.

[Ouvrir le site publié](https://mayer-arthur.github.io/site-quarto-personnel/) · [Dépôt source](https://github.com/mayer-arthur/site-quarto-personnel)

## Réalisations présentées

| Réalisation | Page publique | Source dans le dépôt du cours |
|---|---|---|
| Défi 2, cardinalité des jointures et calculs | [Étude de cas](https://mayer-arthur.github.io/site-quarto-personnel/pages/realisations/defi-2.html) | Portfolio, semaine 8, bilan et rapport-defi-2.html |
| GitHub Actions et actualisation Shiny | [Étude de cas](https://mayer-arthur.github.io/site-quarto-personnel/pages/realisations/github-actions.html) | Projet, GitAction/R, GitAction/tests, app/R et notes Quarto de GitAction et Application |

La première réalisation inclut une démonstration interactive sur des données fictives. La seconde explique la fusion quotidienne des indicateurs, les tests de collecte et le cache de Shiny. Les justifications techniques précisent les choix, les comparaisons et leurs limites pour STT-6230.

## Version et remise

La mise à jour locale du **10 décembre 2026** intègre les sources suivantes.

- Portfolio au commit `40709ec` du 8 décembre, avec le bilan personnel relu et trois preuves de reproduction.
- Projet au commit `352892e` du 10 décembre, après un pull en avance rapide depuis `925d42a`.
- Huit pages du site, quatorze cartes de semaines et sept filtres thématiques.

**Commit du site à évaluer** — [2478ec37ee52abeb08dd95bf74986b866aa84f9a](https://github.com/mayer-arthur/site-quarto-personnel/commit/2478ec37ee52abeb08dd95bf74986b866aa84f9a), créé le 10 décembre 2026. Il contient les sources et le rendu de la version complète. Le commit documentaire suivant consigne cette référence.

Le lien du site et la trace du Défi 2 figurent déjà dans le README du portfolio. Le gabarit local indique le **16 décembre 2026 à 23 h 55** pour le site. Les modalités applicables restent celles du cours. [Consignes du site personnel](https://aureliennicosiaulaval.github.io/programmation-pour-la-science-des-donnees/site-personnel.html)

## Où modifier le site

| Emplacement | Rôle |
|---|---|
| [index.qmd](index.qmd) | Accueil et présentation des travaux |
| [pages/cours.qmd](pages/cours.qmd) | Quatorze cartes filtrables, extraits et jalons |
| [pages/parcours.qmd](pages/parcours.qmd) | Parcours et synthèse du bilan |
| [pages/projet.qmd](pages/projet.qmd) | Parcours visuel du projet |
| [pages/realisations/](pages/realisations/) | Les deux études de cas |
| [pages/declaration-ia.qmd](pages/declaration-ia.qmd) | Déclaration publique des usages de l’IA |
| [assets/](assets/) | Style, favicon, visuels SVG et interactions JavaScript |
| [atelier/](atelier/) | Agents, skills, prompts, sources et suivi |
| [docs/index.html](docs/index.html) | Point d’entrée du site généré |

Les sources à modifier sont les fichiers QMD et les ressources dans assets. Le dossier docs est régénéré par Quarto.

## Rendre et publier une mise à jour

Ouvrir le projet RStudio depuis ce dépôt, puis lancer `quarto preview` pour travailler ou `quarto render` pour produire les fichiers dans docs. Sur ce poste, Quarto est fourni avec RStudio.

Le dépôt se trouve maintenant dans `Documents/SCHOOL + INTERNSHIP/site-quarto-personnel`. En cas de refus d’accès OneDrive ou d’erreur de fichier temporaire, utiliser cette copie de rendu depuis la racine du dépôt.

```powershell
$stage = Join-Path (Get-Location).Path ('.quarto/rendu-' + [guid]::NewGuid().ToString('N'))
$renderTemp = Join-Path $stage 'temp'
New-Item -ItemType Directory -Path $renderTemp -Force | Out-Null
Copy-Item -LiteralPath 'index.qmd','_quarto.yml','.nojekyll','pages','assets' -Destination $stage -Recurse -Force
$previousTemp = $env:TEMP
$previousTmp = $env:TMP
try {
  $env:TEMP = $renderTemp
  $env:TMP = $renderTemp
  & 'C:/Program Files/RStudio/resources/app/bin/quarto/bin/quarto.exe' render $stage
  if ($LASTEXITCODE -ne 0) { throw 'Le rendu a échoué.' }
  Get-ChildItem -LiteralPath (Join-Path $stage 'docs') -Force |
    Copy-Item -Destination 'docs' -Recurse -Force
} finally {
  $env:TEMP = $previousTemp
  $env:TMP = $previousTmp
}
```

Vérifier le site local, puis inclure les sources et docs dans le commit et le push. GitHub Pages publie la branche main, dossier /docs. Inclure les nouvelles ressources dans la copie de rendu et vérifier les anciennes sorties si une page est retirée.

## Reprendre avec les agents

Lire [AGENTS.md](AGENTS.md), puis utiliser l’agent [Sources](atelier/sources/AGENTS.md) pour les preuves et l’agent [Quarto](atelier/quarto/AGENTS.md) pour les pages. La skill [actualiser-parcours](atelier/quarto/actualiser-parcours/SKILL.md) guide l’ajout des semaines. Les [prompts](atelier/CONTEXTE.md), la [progression](atelier/suivi/progression.md) et l’[AI-log](atelier/suivi/ai-log.md) conservent l’état de travail.

Les dépôts voisins servent de sources. Les pulls demandés explicitement sont réalisés dans ces dépôts, puis les adaptations du site restent ici. Les données et les configurations privées du projet restent dans leur dépôt.

[Gabarit du cours](atelier/site-personnel-demarrage.zip) · [Attribution et licence](LICENSE.txt)
