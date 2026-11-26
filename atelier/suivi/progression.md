# Progression du site

## Base du 6 novembre 2026

- [x] Créer la navigation et une page qui couvre les modules, les défis, les jalons et le projet.
- [x] Rédiger les deux études de cas à partir des traces retenues.
- [x] Installer dans le dépôt les consignes des agents, leurs skills et les prompts de reprise.
- [x] Rendre les sept pages avec Quarto 1.5.57 et vérifier 158 liens et ressources HTML, les liens Markdown et les métadonnées des deux skills.
- [ ] Compléter la chronologie pour les semaines 13 et 14 et documenter les prochains livrables du projet.
- [ ] Ajouter les détails de présentation qu’Arthur veut rendre publics et relire les études de cas dans sa voix.
- [ ] Vérifier les consignes officielles et les liens que le site pourra rendre publics.
- [ ] Préparer la remise quand le site sera prêt. Le README contient l’URL, le dépôt source et les pages des réalisations. Le commit à évaluer reste à renseigner. Le README du portfolio contient maintenant le lien du site et la trace du Défi 2.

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
