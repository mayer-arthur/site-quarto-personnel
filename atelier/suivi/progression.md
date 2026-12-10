# Progression du site

## Base du 6 novembre 2026

- [x] Créer la navigation et une page qui couvre les modules, les défis, les jalons et le projet.
- [x] Rédiger les deux études de cas à partir des traces retenues.
- [x] Installer dans le dépôt les consignes des agents, leurs skills et les prompts de reprise.
- [x] Rendre les sept pages avec Quarto 1.5.57 et vérifier 158 liens et ressources HTML, les liens Markdown et les métadonnées des deux skills.
- [x] Compléter les cartes des semaines 13 et 14 et intégrer les dernières traces du projet.
- [x] Compléter les pages à partir des travaux et du bilan personnel documentés, sans objectif personnel ajouté.
- [ ] Vérifier les consignes officielles et les liens que le site pourra rendre publics.
- [x] Formaliser dans le README les liens du site, du dépôt source, des deux réalisations et leurs traces d’origine.
- [x] Renseigner le commit du site à évaluer dans le README.
- [ ] Vérifier la version publique après son déploiement.

## Organisation des fichiers

Les sources des pages sont regroupées dans `pages/`, les réalisations dans `pages/realisations/` et le suivi dans `atelier/suivi/`. L’accueil reste à la racine et les anciennes adresses des pages sont prises en charge par des redirections Quarto.

Pour chaque nouvelle séance, noter la page touchée, la preuve et le résultat du contrôle. [Registre des traces](../sources/traces.md) · [AI-log](ai-log.md) · [Prompts de reprise](../CONTEXTE.md).

## Présentation visuelle

La palette et la mise en page sont centralisées dans `assets/styles.css`. Le rendu des sept pages et les liens locaux ont été vérifiés.

## 7 novembre 2026 — Structure visuelle

Navigation, bandeaux, tableaux, cartes et pied de page partagent la palette bordeaux, or, noir et ivoire. Les variantes pour les petits écrans sont dans la feuille de style.

## 13 novembre 2026 — Parcours et semaine 10

Le parcours est développé autour de quatre étapes validées par Arthur. La semaine 10 est ajoutée à la chronologie. La skill actualiser-parcours et les prompts indiquent comment poursuivre les mises à jour avec validation préalable. Les prochaines semaines à documenter sont les semaines 11 à 14.


Contrôles de cette mise à jour terminés. Les sept pages ont été générées, les quatre étapes du parcours et la présence de la semaine 10 dans le tableau ont été contrôlées, ainsi que les liens et ressources locaux. Les 57 liens documentaires et les métadonnées des trois skills ont aussi été vérifiés. Quarto a signalé des refus d’accès au nettoyage des fichiers temporaires après génération.

## 13 novembre 2026 — Accueil et aperçus

La présentation et le bloc En ce moment complètent l’accueil. Les deux réalisations disposent d’un aperçu SVG et d’un accès direct dans le menu. Le favicon est dans assets/favicon.svg. Le nom personnel a été retiré des déclarations et du journal IA du site, y compris du pied de page commun.


Vérification terminée. Les sept pages ont été rendues, les 203 liens et ressources HTML ainsi que 66 liens dans les sources et la documentation ont été contrôlés. Les trois SVG sont valides. La déclaration source, son HTML, sa redirection et le journal IA du site ne contiennent plus le nom personnel. Quarto a encore signalé des refus d’accès lors du nettoyage temporaire après génération.

## 13 novembre 2026 — Exploration interactive

Les dix semaines sont présentées dans des cartes filtrables. Les semaines 1 et 5 ont une trace documentaire et les autres un extrait identifié. La démonstration du Défi 2 emploie des données fictives, une clé sélectionnable et un doublon facultatif. La page projet relie les sources, la collecte, l’historique, les résultats et Shiny.


Contrôles terminés. Les huit pages sont générées. Les dix cartes, les cinq étapes du projet et 323 liens, ancres et ressources ont été vérifiés. Un test JavaScript sous Node avec un DOM simulé couvre les six filtres, la remise à zéro, les attributs ARIA et les quatre combinaisons de clé et de doublon. La déclaration générée et le journal IA restent sans nom personnel. Le rendu visuel dans un navigateur reste à examiner. Quarto signale encore un refus d’accès au nettoyage temporaire après génération.

## 26 novembre 2026 — Mise à jour des sources

Les agents Sources ont examiné le portfolio et le projet en lecture seule. Les semaines 11 et 12 sont intégrées aux cartes avec un filtre Performance. L’accueil, le parcours, la page projet, la réalisation GitHub Actions et le schéma décrivent désormais les changements du 15 au 26 novembre.

Le comptage local de l’historique confirme 800 lignes, 50 dates et aucun doublon. Les essais Shiny sont documentés au 25 novembre. Les semaines 13 et 14, le bilan personnel et la sélection définitive de l’approfondissement restent à préparer. La disponibilité distante de l’application reste à vérifier.


Vérifications de cette actualisation terminées. Huit pages générées, douze cartes et sept filtres. Les tests JavaScript couvrent les filtres, leur remise à zéro et les quatre combinaisons de la démonstration de jointure. Les liens, les ancres et les ressources générées ont été contrôlés. La déclaration rendue et le journal IA restent sans nom personnel. Quarto signale encore un refus d’accès lors du nettoyage temporaire après génération. L’ouverture distante de l’application Shiny et l’affichage visuel des pages restent à vérifier.

## 26 novembre 2026 — Présentation corrigée

L’accueil et la conclusion du parcours présentent désormais les travaux et les prochaines étapes. L’objectif personnel non validé a été retiré et les consignes des agents ont été précisées.


## 10 décembre 2026 — Contenu de fin de session

Les quatorze semaines sont intégrées. Le Défi 3 et le bilan final complètent le parcours. L’approfondissement retenu et la relecture personnelle sont documentés dans le portfolio au 8 décembre, ainsi que les trois reproductions ciblées.

Le projet décrit les indicateurs conservés progressivement, les contrôles de fraîcheur des pages et les périodes distinctes. Les limites de l’historique intégré et du déploiement récent sont explicites. Le README formalise les deux réalisations et leurs sources. La prochaine action de remise est le choix du commit final puis la vérification de la version publiée.


Contrôles finaux du 10 décembre. Huit pages ont été générées, avec quatorze cartes, sept filtres et un index de recherche couvrant les huit pages. Les 353 liens, ancres et ressources locaux ainsi que les 70 liens documentaires ont été vérifiés. Les filtres, leur remise à zéro, les états ARIA et les quatre combinaisons de la jointure passent les tests JavaScript sur DOM simulé. Les déclarations générées et le journal IA restent sans nom personnel.

Les dépôts sources sont propres et synchronisés après les pulls. Le CSV a été recompté en lecture seule, avec 1 472 lignes et 92 dates, 16 régions par date et aucun doublon. Le rendu final s’est terminé sans erreur. L’inspection visuelle dans un navigateur et le déploiement des évolutions récentes de Shiny restent à confirmer. Le README identifie le commit de remise comme dernière donnée à renseigner après le commit final du site.