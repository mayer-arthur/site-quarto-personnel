# AI-log du site personnel

## 6 novembre 2026 — Architecture et première rédaction

- **Outil** — OpenAI Codex, avec deux sous-agents de lecture pour le Défi 2 et le dossier GitAction.
- **Demande** — construire une base qui couvre le cours entier, mettre en valeur les deux réalisations choisies et préparer deux rôles, des skills, des prompts et des fichiers de suivi.
- **Contributions retenues** — structure Quarto, première rédaction, repérage des preuves, contrôle de l’instantané CSV et procédures de reprise.
- **Adaptations** — le cours a sa propre page, les réalisations sont séparées et les journaux de travail restent hors du site généré. L’analyse des travaux s’appuie sur les traces existantes.
- **Vérifications** — gabarit local et sources du portfolio et du projet rapprochés. Le CSV a été contrôlé localement en lecture seule. Les vérifications du Défi 2 sont rapportées d’après le bilan et le HTML. Codex a rendu les sept pages et vérifié les liens et ressources locaux.
- **À relire** — Une relecture personnelle permettra de valider la formulation à la première personne et compléter la présentation. Cette entrée décrit le travail du site. Les usages historiques des travaux restent dans leurs journaux sources.

La [déclaration publique](../../pages/declaration-ia.qmd) synthétise les usages significatifs qui ont influencé le site.

## 6 novembre 2026 — Rangement du dépôt

Codex a regroupé les sources Quarto et les fichiers de suivi à la demande reçue. Les sept pages ont été régénérées, les six redirections contrôlées et les liens locaux vérifiés.

## 6 novembre 2026 — Refonte visuelle

Codex a adapté la palette proposée dans la demande et créé la feuille de style ainsi que le bandeau et les cartes de l’accueil. Le rendu Quarto, la structure HTML et les ressources locales des sept pages ont été vérifiés. Le navigateur intégré a bloqué l’aperçu du fichier local.

## 7 novembre 2026 — Harmonisation de la présentation

À la demande reçue, Codex a harmonisé la navigation, les bandeaux des pages intérieures, le sommaire, les tableaux, les cartes et le pied de page. Les règles pour les petits écrans sont centralisées dans la feuille de style.

## 13 novembre 2026 — Parcours et semaine 10

- **Outil** — Codex.
- **Demande** — développer le parcours en quatre étapes, ajouter la semaine 10 et actualiser la documentation et les skills après validation.
- **Apports retenus** — rédaction du parcours, présentation en étapes, ligne de chronologie, skill actualiser-parcours et consigne de validation préalable.
- **Vérifications** — lecture du bilan et du script de semaine 10 et de l’entrée IA du portfolio. Le script R n’a pas été relancé.
- **Adaptations** — la semaine est terminée selon la confirmation reçue. Les échecs de tests restent présentés comme un diagnostic de la fonction de départ. Le texte s’appuie sur les apprentissages déjà documentés.


Contrôles de cette mise à jour terminés. Les sept pages ont été générées, les quatre étapes du parcours et la présence de la semaine 10 dans le tableau ont été contrôlées, ainsi que les liens et ressources locaux. Les 57 liens documentaires et les métadonnées des trois skills ont aussi été vérifiés. Quarto a signalé des refus d’accès au nettoyage des fichiers temporaires après génération.

## 13 novembre 2026 — Accueil, aperçus et déclarations IA

- **Outil** — Codex.
- **Demande** — ajouter les éléments proposés pour l’accueil et la navigation, et retirer le nom personnel des déclarations IA.
- **Apports retenus** — présentation fondée sur les traces disponibles, bloc En ce moment daté, deux visuels SVG, menu des réalisations et favicon.
- **Adaptations** — reformulation des mentions nominatives dans ce journal et la déclaration publique. Le pied de page commun emploie une formulation neutre pour que la déclaration générée reste sans nom.
- **Corrections** — deux erreurs de texte dans la page Défi 2 ont été corrigées.
- **Portée** — les journaux des dépôts voisins restent des sources en lecture seule. Les valeurs illustrées proviennent des traces déjà documentées.


Vérification terminée. Les sept pages ont été rendues, les 203 liens et ressources HTML ainsi que 66 liens dans les sources et la documentation ont été contrôlés. Les trois SVG sont valides. La déclaration source, son HTML, sa redirection et le journal IA du site ne contiennent plus le nom personnel. Quarto a encore signalé des refus d’accès lors du nettoyage temporaire après génération.

## 13 novembre 2026 — Cartes, jointure et projet

- **Outil** — Codex.
- **Demande** — rendre les semaines explorables avec filtres et code, ajouter une interaction au Défi 2 et une page projet.
- **Apports retenus** — dix cartes, six filtres, extraits courts, démonstration à trois lots fictifs avec option de doublon, page projet et navigation.
- **Sources examinées** — scripts des semaines 2, 3, 4, 6, 9 et 10, QMD de semaine 7, rapport HTML de semaine 8 et bilans des semaines 1 et 5. Script GitAction, workflow et entrée de l’application Shiny consultés en lecture seule.
- **Adaptations** — la proposition incorrecte de semaine 8 est signalée comme telle. Les extraits conservent leur contexte et ne sont pas annoncés comme exécutables isolément. Les scripts R et la collecte distante ne sont pas relancés.


Contrôles terminés. Les huit pages sont générées. Les dix cartes, les cinq étapes du projet et 323 liens, ancres et ressources ont été vérifiés. Un test JavaScript sous Node avec un DOM simulé couvre les six filtres, la remise à zéro, les attributs ARIA et les quatre combinaisons de clé et de doublon. La déclaration générée et le journal IA restent sans nom personnel. Le rendu visuel dans un navigateur reste à examiner. Quarto signale encore un refus d’accès au nettoyage temporaire après génération.

## 26 novembre 2026 — Actualisation du portfolio et du projet

- **Outil** — Codex, avec deux agents Sources et un agent Quarto.
- **Demande** — actualiser le site à partir des évolutions des deux dépôts sources.
- **Contributions retenues** — cartes des semaines 11 et 12, filtre Performance, accueil et parcours actualisés, projet et réalisation étendus à l’actualisation Shiny, schéma corrigé, README et suivi.
- **Vérifications** — lecture des bilans, des scripts, des mesures enregistrées, de la fiche de validation et des contributions. Un comptage en lecture seule du CSV a confirmé 800 lignes, 50 dates, 16 régions par date et l’absence de doublons.
- **Limites** — les exécutions R et les essais Shiny décrits dans les pages sont rapportés d’après les traces. La collecte et les scripts R n’ont pas été relancés. L’outil web n’a pas permis de confirmer l’ouverture du lien de l’application.
- **Adaptation significative** — la règle de conservation quotidienne est corrigée dans les textes et le visuel. Depuis le 15 novembre, le dernier passage accepté remplace le précédent.


Vérifications de cette actualisation terminées. Huit pages générées, douze cartes et sept filtres. Les tests JavaScript couvrent les filtres, leur remise à zéro et les quatre combinaisons de la démonstration de jointure. Les liens, les ancres et les ressources générées ont été contrôlés. La déclaration rendue et le journal IA restent sans nom personnel. Quarto signale encore un refus d’accès lors du nettoyage temporaire après génération. L’ouverture distante de l’application Shiny et l’affichage visuel des pages restent à vérifier.

## 26 novembre 2026 — Correction de la présentation

À la demande reçue, Codex a retiré l’objectif personnel attribué dans l’accueil et repris dans la conclusion du parcours. La présentation est recentrée sur les travaux du cours, les réalisations, les jalons et le projet. Les consignes des agents précisent de ne pas déduire un objectif personnel d’un bilan ponctuel.


## 10 décembre 2026 — Finalisation du site

- **Outil** — Codex, deux agents Sources et un agent Quarto.
- **Demande** — faire les pulls du portfolio et du projet, puis compléter le site avec les nouvelles informations.
- **Apports retenus** — cartes des semaines 13 et 14, synthèse du bilan relu, distinction des reproductions enregistrées, mise à jour de la règle de fusion, des chiffres et des périodes du projet. README de remise, provenance du Défi 2 et justification technique complétés.
- **Vérifications des sources** — le portfolio est déjà à jour à `40709ec`. Le projet avance en fast-forward de `925d42a` à `352892e`. Les productions et les contrôles du bilan ont été lus dans leurs fichiers.
- **Contrôle exécuté** — le test de collecte a été réexécuté par un agent dans une copie isolée, sous R 4.3.1, sans réseau. Les groupes de contrôles passent. Les exécutions du portfolio du 8 décembre et les essais Shiny du 25 novembre restent rapportés d’après leurs traces.
- **Adaptations** — l’objectif personnel rejeté demeure absent. Les données et les configurations privées restent dans les dépôts sources. La note du Défi 3 et une évaluation du jalon 3 ne sont pas attribuées.
- **Limites** — provenance détaillée de l’historique ajouté au projet et déploiement des dernières évolutions Shiny à confirmer. Le commit final du site reste à désigner lors de la remise.


Contrôles finaux du 10 décembre. Huit pages ont été générées, avec quatorze cartes, sept filtres et un index de recherche couvrant les huit pages. Les 353 liens, ancres et ressources locaux ainsi que les 70 liens documentaires ont été vérifiés. Les filtres, leur remise à zéro, les états ARIA et les quatre combinaisons de la jointure passent les tests JavaScript sur DOM simulé. Les déclarations générées et le journal IA restent sans nom personnel.

Les dépôts sources sont propres et synchronisés après les pulls. Le CSV a été recompté en lecture seule, avec 1 472 lignes et 92 dates, 16 régions par date et aucun doublon. Le rendu final s’est terminé sans erreur. L’inspection visuelle dans un navigateur et le déploiement des évolutions récentes de Shiny restent à confirmer. Le README identifie le commit de remise comme dernière donnée à renseigner après le commit final du site.

## 10 décembre 2026 — Commit et envoi demandés

Le commit 2478ec37ee52abeb08dd95bf74986b866aa84f9a conserve les sources et le rendu final. Le README référence cette version pour la remise. Un second commit documentaire enregistre son identifiant avant l’envoi demandé sur GitHub.