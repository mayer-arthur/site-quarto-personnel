# Registre des traces

Les chemins ci-dessous sont relatifs aux dépôts indiqués. Le registre sert à vérifier les pages du site avant d’ajouter une affirmation ou un lien public.

| Sujet | Source | Constat et limite |
|---|---|---|
| Site personnel | `atelier/site-personnel-demarrage.zip`, README et QMD du gabarit | Site distinct, deux réalisations, approfondissement STT-6230, déclaration IA et sortie dans `docs/`. Le gabarit annonce le 16 décembre 2026 à 23 h 55. |
| Chronologie et jalons du portfolio | Portfolio `README.md`, `semaines/semaine-01/README.md` à `semaines/semaine-09/README.md`, `docs/progression.md` | Semaines 1 à 9 documentées. Les semaines 3, 9 et 14 structurent le suivi. La semaine 14 correspond à un bilan à venir. |
| Défi 1 et entraînement | Portfolio `semaines/semaine-05/README.md` et `semaines/semaine-07/README.md` | Retour sur la validation et la reproductibilité, puis correction de chemins dans l’entraînement. |
| Défi 2 | Portfolio `semaines/semaine-08/README.md`, `rapport-defi-2.html` dans la même semaine, commit `71e1bf8` | Clé composite, 25 contre 10 lignes pour le scénario après, L10 manquant et vérification L01. Analyse consultable, sources et données à réunir pour la relancer. |
| IA pour le Défi 2 | Portfolio `docs/ai-log.md`, entrées des 20 et 21 octobre | ChatGPT pour l’entraînement le 20, puis programmation, validation et rapport le 21. Les contrôles de l’analyse sont rapportés dans les traces. |
| Projet d’équipe | Projet `README.md`, `docs/proposition.md`, commit `e2a4044` | Proposition du 7 octobre, répartition initiale des rôles, première version Shiny le 30 octobre. |
| Contribution GitHub Actions | Projet `docs/GitAction/explication_collecte.qmd`, `docs/GitAction/R/collecte_indexsante.R`, `.github/workflows/collecte-urgences.yml`, commit `9be82a3` | Guide et script révisés le 1er novembre. Trois passages planifiés, une observation conservée par date–région. |
| Contrôle du CSV | Projet `docs/GitAction/DATA/urgences_historique.csv` | L’agent a vérifié 400 lignes, 25 dates, 16 régions par date et aucun doublon. Les 25 lignes de Mauricie et Centre-du-Québec ont leurs trois indicateurs manquants. Aucune exécution distante. |
| Procédures reprises | Portfolio `AGENTS.md` et `.agents/skills/` | Les procédures de bilan, d’audit et de reproductibilité ont inspiré la séparation des faits, preuves et contrôles dans l’atelier du site. |

## Semaine 10 et mise à jour du parcours — 13 novembre 2026

Le bilan `semaines/semaine-10/README.md`, le script `semaines/semaine-10/Script R/Exercices semaine 10.R` et l’entrée du 11 novembre dans `docs/ai-log.md` du portfolio documentent les exercices 1 à 8. Ils couvrent les méthodes S3, un objet S4, le coefficient d’asymétrie et des tests. Le script et le bilan ont été lus pendant cette séance. Le script n’a pas été relancé. Le bilan rapporte une exécution par Codex et des échecs attendus pour la fonction étudiée.

Arthur confirme le 13 novembre que la semaine est terminée. Cette confirmation complète le bilan antérieur, qui indiquait encore une relecture à faire. Elle ne constitue pas une correction des défauts détectés par les tests.

Les étapes du parcours s’appuient aussi sur les bilans des semaines 4, 5, 7 et 8, le suivi du portfolio et les traces GitAction déjà relevées.


## Aperçus visuels — 13 novembre 2026

Les SVG de assets/visuels/ synthétisent les traces du Défi 2 et de GitAction décrites plus haut. Le visuel Défi 2 compare 25 et 10 lignes dans le scénario après. Le visuel GitHub Actions représente le lancement, la collecte en R et le commit conditionnel du CSV. La présentation de l’accueil reprend le cours suivi, les outils pratiqués et l’objectif d’autonomie documenté dans le bilan du Défi 2.


## Cartes et code — 13 novembre 2026

Les extraits des semaines 2, 3, 4, 6, 9 et 10 proviennent des scripts R sous leurs dossiers hebdomadaires. Celui de semaine 7 vient de rapport/rapport.qmd. Celui de semaine 8 reprend la proposition incorrecte du rapport-defi-2.html et reste étiqueté comme un diagnostic. Les semaines 1 et 5 renvoient à leur bilan. Aucun code absent n’a été reconstitué comme production personnelle.

La page projet reprend docs/proposition.md, docs/GitAction/R/collecte_indexsante.R, .github/workflows/collecte-urgences.yml et app/app.R du projet. Les fichiers ont été inspectés en lecture seule. L’extrait distinct est tiré du script GitAction. L’état décrit de l’application correspond aux fichiers locaux.

La démonstration de jointure est un exemple pédagogique original à trois lots. Elle ne reprend aucune donnée ni aucun résultat numérique du rapport d’évaluation.


## Actualisation du 26 novembre 2026

L’agent Sources a examiné séparément le portfolio et le projet en lecture seule. L’agent Quarto a actualisé l’accueil, les cartes et le parcours. Les identifiants ci-dessous désignent les commits des dépôts sources.

| Élément | Source précise | Fait établi et portée |
|---|---|---|
| Semaine 11 | Portfolio `semaines/semaine-11/README.md`, `R/Exercices semaine 11.R`, commits `f72afce` et `97e14f7` du 18 novembre | Exercices 9 à 14, versions de coef_asym, retrait des NA avant calcul de n, erreurs et avertissements. Exécution et contrôles locaux rapportés dans le bilan, test historique avec condition de longueur supérieure à un expliqué. Aucune réexécution pendant cette mise à jour. |
| Semaine 12 | Portfolio `semaines/semaine-12/README.md`, `R/Exercices semaine 12.R`, `resultats/`, commit `b62f189` du 25 novembre | Tests, quinze méthodes chronométrées sur trois séries, mémoire, simulations, parallèle et métaprogrammation. Résultats enregistrés avec R 4.3.1 sous Windows 11. Temps dépendants de la machine, démarrage et export exclus des mesures parallèles. |
| Jalon 3 | Portfolio `docs/preparation-jalon-3.md` et `docs/progression.md` | Bilan final en préparation. Semaines 13 et 14 absentes des productions examinées, approfondissement STT-6230 encore à sélectionner. |
| Défi 2 | Portfolio `semaines/semaine-08/`, comparaison Git depuis `71e1bf8` | Aucun changement. Rapport consultable, sources et données toujours à réunir pour relancer l’analyse. |
| Conservation du dernier passage | Projet `docs/GitAction/R/collecte_indexsante.R`, commit `9e0cd4b` du 15 novembre | Nouvelles données placées avant l’historique, puis distinct date–région. Rejet d’un passage entièrement dépourvu d’indicateurs numériques. Cette entrée remplace la description antérieure de la première observation conservée. |
| Workflow principal | Projet `.github/workflows/collecte-urgences.yml` | Horaires inchangés, 03 h 55, 11 h 55 et 20 h 55 Toronto, lancement manuel, seul le CSV est ajouté au commit. |
| Actualisation Shiny | Projet `app/R/donnees_urgences.R`, `app/app.R`, `app/tests/verifier_actualisation.R`, commit `86af8c5` du 23 novembre | Validation de schéma, dates, régions, clé et mesures. Lecture GitHub toutes les 900 secondes, cache en cas d’erreur, rejet d’un historique plus ancien ou tronqué. |
| Contributions et guide | Projet `docs/contributions.md`, `docs/Application/explication_automatisation.qmd`, commit `ca86eb2` du 26 novembre | Contribution à la collecte principale, au prototype app-test, à l’actualisation, à la documentation et au style de l’application. |
| Essais Shiny | Projet `docs/validation.md`, commit `89dad1a` du 25 novembre | Essais locaux rapportés sous macOS 15.6.1 et R 4.3.2. Dates, graphiques, tableaux, actualisation, panne et filtre régional contrôlés selon la fiche. |
| Instantané CSV | Projet `docs/GitAction/DATA/urgences_historique.csv` | Comptage local refait en lecture seule, 800 lignes, 50 dates du 8 octobre au 26 novembre, 16 régions par date, zéro doublon. Les 50 lignes de Mauricie et Centre-du-Québec ont leurs trois indicateurs manquants. |
| Lien d’application | Projet `app/README.md` | Adresse https://ninivecv.shinyapps.io/appShiny/ documentée. L’outil web n’a pas pu l’ouvrir le 26 novembre. Disponibilité distante non confirmée pendant cette séance. |

Les extraits des cartes 11 et 12 viennent des scripts de leurs semaines. Les données du projet et les fichiers de configuration privés ne sont pas recopiés dans le site.


## Finalisation du 10 décembre 2026

Les dépôts sont maintenant dans Documents/SCHOOL + INTERNSHIP. Le pull du portfolio confirme le commit `40709ec`, déjà à jour. Le projet a avancé de `925d42a` à `352892e` et ne présente aucune modification locale après le pull.

### Portfolio et bilan

- `semaines/semaine-13/README.md` et `defi-3/` documentent le Défi 3 du 2 décembre, le contre-exemple sur les extrêmes répétés, l’objet S3 et les méthodes d’affichage. La note reste inconnue.
- `semaines/semaine-14/README.md`, `docs/bilan-final.md` et `docs/preparation-jalon-3.md` documentent le bilan du 8 décembre. Le commit `40709ec` confirme la relecture personnelle et le choix de la comparaison de méthodes de semaine 12 pour l’approfondissement STT-6230.
- `semaines/semaine-14/resultats/20261208-130044-44845ce6667c/bilan.csv` conserve trois statuts VERIFIE, pour la semaine 12, le script du Défi 3 et son rendu Quarto. Les exécutions ont eu lieu sous R 4.3.1 dans des copies temporaires. Leur HTML n’a pas fait l’objet d’une inspection visuelle complète.
- Le Défi 2 reste inchangé et consultable dans le HTML de semaine 8. Ses sources et données ne sont toujours pas réunies dans le portfolio.

### Projet et collecte courante

- `docs/GitAction/R/collecte_indexsante.R` vérifie la date des pages, cible leurs cartes principales et fusionne les mesures par indicateur. La première valeur finie de chaque indicateur du jour est conservée et les passages suivants complètent les trous. Cette entrée remplace la règle de dernier passage décrite au 26 novembre.
- `docs/GitAction/tests/verifier_collecte.R` a été réexécuté le 10 décembre par l’agent Sources dans une copie isolée sous R 4.3.1, sans réseau ni écriture dans le CSV source. Les quatre groupes de contrôles passent avec un code de sortie 0.
- `.github/workflows/collecte-urgences.yml` ajoute une concurrence par branche, exécute le test avant la collecte et n’enregistre que les changements du CSV.
- L’instantané CSV au commit `352892e` comprend 1 472 lignes, 92 dates du 10 septembre au 10 décembre et 16 régions par date, sans doublon date–région. Les journées du 29 et 30 novembre, du 1er, du 5 et du 6 décembre sont entièrement sans mesure. Mauricie et Centre-du-Québec n’a aucune des trois mesures sur les 92 dates.
- L’ajout historique du commit `7bff0d2` du 8 décembre apporte 448 lignes, soit 28 dates antérieures au 8 octobre. La provenance détaillée de ces lignes reste à expliquer dans le projet. La période du CSV ne prouve pas un fonctionnement du workflow depuis septembre.
- `app/R/donnees_urgences.R` accepte une dernière journée sans mesure si elle compte 16 régions et si l’historique contient au moins une mesure finie. Les historiques anciens ou tronqués sont toujours rejetés, le cache est préservé et les dates de collecte et de mesure sont distinguées.
- Les essais Shiny restent ceux rapportés le 25 novembre dans `docs/validation.md`. Les tests plus récents de l’application ont été inspectés, sans être relancés pendant cette séance. Les métadonnées de déploiement examinées ne confirment pas le redéploiement des modifications de décembre.

### Remise du site

Le gabarit local demande deux réalisations, une justification technique approfondie, une déclaration IA et les liens et le commit d’évaluation dans le README. La page officielle reste à confirmer en ligne. L’échéance conservée est celle du gabarit, le 16 décembre à 23 h 55. Le commit d’évaluation doit être fixé après le commit final du site.
