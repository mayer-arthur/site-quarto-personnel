# Site Quarto personnel — Arthur Mayer

Site du cours STT-6230 à l’Université Laval, automne 2026. La page [Le cours](pages/cours.qmd) rassemble les modules, les défis, les jalons et le projet. Les deux réalisations sont le [Défi 2](pages/realisations/defi-2.qmd) et la [collecte GitHub Actions](pages/realisations/github-actions.qmd).

La page [Parcours](pages/parcours.qmd) présente quatre étapes d’apprentissage. Le cours présente les semaines 1 à 12 dans des cartes filtrables avec extraits de code et traces. Le [projet d’équipe](pages/projet.qmd) dispose d’un parcours visuel, actualisé avec la collecte corrigée et le cache Shiny. Le filtre Performance donne accès aux comparaisons de semaine 12.

Le site est publié sur [GitHub Pages](https://mayer-arthur.github.io/site-quarto-personnel/). Pour le mettre à jour, régénérer `docs/`, puis inclure les sources et le rendu dans le commit et le push.

## Où trouver les fichiers

| Emplacement | Contenu |
|---|---|
| [index.qmd](index.qmd) | Source de la page d’accueil. |
| [pages/](pages/) | Cours, parcours et déclaration IA. |
| [pages/realisations/](pages/realisations/) | Sommaire, Défi 2 et GitHub Actions. |
| [assets/interactions.js](assets/interactions.js) | Filtres des semaines et démonstration de jointure. |
| [assets/visuels/](assets/visuels/) | Aperçus SVG des réalisations. |
| [assets/favicon.svg](assets/favicon.svg) | Icône de l’onglet. |
| [assets/styles.css](assets/styles.css) | Palette et mise en page du site. |
| [atelier/](atelier/) | Prompts, agents, skills, traces et suivi. |
| [docs/](docs/) | Site généré. Ouvrir [index.html](docs/index.html) pour le consulter. |

Modifie les fichiers `.qmd` pour changer le contenu. Quarto régénère les fichiers HTML dans `docs/`.

## Rendre le site

Lancer `quarto render` depuis la racine, puis ouvrir `docs/index.html`. Pour un aperçu, lancer `quarto preview`. Sur ce poste, Quarto est fourni avec RStudio.

Si OneDrive refuse le remplacement de `docs/` ou du cache, voici la procédure PowerShell vérifiée depuis la racine.

```powershell
$stage = Join-Path (Get-Location).Path ('.quarto/stage-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $stage -Force | Out-Null
Copy-Item -LiteralPath 'index.qmd','_quarto.yml','.nojekyll','pages','assets' -Destination $stage -Recurse -Force
& 'C:/Program Files/RStudio/resources/app/bin/quarto/bin/quarto.exe' render $stage
if ($LASTEXITCODE -ne 0) { throw 'Le rendu a échoué.' }
Get-ChildItem -LiteralPath (Join-Path $stage 'docs') -Force |
  Copy-Item -Destination 'docs' -Recurse -Force
```

Inclure les ressources des pages dans la copie si de nouveaux fichiers sont ajoutés. Si une page est retirée, vérifier que son ancien HTML ne subsiste pas dans `docs/`.

`docs/` contient le rendu pour GitHub Pages. Le [gabarit](atelier/site-personnel-demarrage.zip) est conservé dans l’atelier. [Attribution du gabarit](LICENSE.txt).

## Reprendre le travail

- [AGENTS.md](AGENTS.md) oriente les demandes vers l’agent Sources ou l’agent Quarto. Les prompts invoquent les rôles et leurs skills par chemin.
- [Prompts](atelier/CONTEXTE.md) pour documenter une semaine ou développer une réalisation.
- [Progression](atelier/suivi/progression.md), [AI-log](atelier/suivi/ai-log.md) et [registre des traces](atelier/sources/traces.md) pour retrouver l’état du travail et les preuves.

Pour ajouter une semaine au cours et au parcours, utiliser [actualiser-parcours](atelier/quarto/actualiser-parcours/SKILL.md). Les agents présentent les changements à Arthur avant toute écriture et attendent sa validation.

Les dépôts voisins du portfolio et du projet servent de sources en lecture seule.

## Remise à préparer

Renseigner l’adresse publique, le dépôt source et le commit à évaluer après publication. Les deux réalisations sont identifiées en haut de cette page. Le gabarit local indique le mercredi 16 décembre 2026 à 23 h 55. Les semaines 13 et 14 et le bilan personnel restent à documenter avant la remise. [Consignes du site personnel](https://aureliennicosiaulaval.github.io/programmation-pour-la-science-des-donnees/site-personnel.html).

Si Quarto affiche une erreur concernant `template.patched`, définir TEMP et TMP pour le processus de rendu dans un dossier temporaire du dépôt permet de contourner le problème observé sur ce poste. Le rendu du 13 novembre a abouti ainsi. Quarto a toutefois signalé un refus d’accès lors du nettoyage de certains fichiers temporaires.

## État au 26 novembre 2026

Les cartes couvrent les douze semaines documentées dans le portfolio. Les nouvelles traces portent sur le débogage, les exceptions, les comparaisons de performance, le calcul parallèle et la métaprogrammation. Le plan du jalon 3 est en préparation.

Le volet projet explique désormais la conservation du dernier relevé accepté de chaque journée et l’actualisation de Shiny à partir de GitHub, avec un cache de secours. L’instantané local examiné compte 800 lignes sur 50 dates. Les essais de l’application sont rapportés d’après la fiche de validation du 25 novembre.

La mise à jour du site relève de la lecture et de la synthèse des sources. Les scripts R du portfolio, la collecte et l’application ne sont pas exécutés par un rendu de ces pages. Les données du projet restent dans leur dépôt d’origine.
