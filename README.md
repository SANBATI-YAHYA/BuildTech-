# Gestion de location de matériel de chantier (BTP)

Projet d'ingénierie informatique — ISMAGI, cycle ingénieur  
**Équipe : Aya Hasoune et Yahya Sanbati**  
**Statut : cadrage du MVP et développement**

## Présentation

Ce projet consiste à concevoir une application web pour centraliser et simplifier la location de matériel de chantier : grues, pelleteuses, échafaudages, compacteurs et autres équipements BTP.

L'application doit aider une agence à gérer ses machines, ses clients et ses réservations dans un même outil. Elle vise notamment à éviter les doubles réservations, à mieux suivre les cautions et à conserver une trace claire de l'état du matériel au départ et au retour.

## Objectifs

- Centraliser les informations sur les machines, les clients et les locations.
- Vérifier la disponibilité du matériel avant toute réservation.
- Suivre le contrat, la caution et les états des lieux pendant tout le cycle de location.
- Donner à l'agence une vue claire sur les locations et l'activité du parc.

## Fonctionnalités prévues pour le MVP

- **Parc de machines** : consulter, ajouter, modifier et archiver les équipements; suivre leur statut et leurs tarifs.
- **Clients** : gérer les coordonnées et consulter l'historique des locations.
- **Réservations** : planifier les locations sur un calendrier et empêcher les chevauchements pour une même machine.
- **Contrats** : créer les contrats à partir des réservations et les exporter en PDF.
- **Cautions** : enregistrer les cautions, les restitutions et les éventuelles retenues.
- **États des lieux** : consigner l'état du matériel au départ et au retour, avec remarques et photos.
- **Tableau de bord** : suivre les retours du jour, l'occupation du parc et les revenus de la période.

Le paiement en ligne, l'application mobile native, le suivi GPS et le portail client ne font pas partie de cette première version.

## Utilisateurs

- **Administrateur** : gère les comptes des agents et le parc de machines, et consulte les indicateurs globaux.
- **Agent de location** : gère les clients, les réservations, les contrats, les cautions et les états des lieux.
- **Client** : ne se connecte pas à l'application dans le MVP; ses demandes sont traitées par l'agent.

## Cycle d'une location

1. Vérifier la disponibilité de la machine pour les dates demandées.
2. Choisir le client, créer la réservation et enregistrer la caution.
3. Générer le contrat de location en PDF.
4. Enregistrer l'état des lieux de départ et remettre le matériel.
5. Enregistrer l'état des lieux de retour.
6. Calculer toute retenue, restituer le solde de la caution et clôturer la location.

## Règles essentielles

- Une machine ne peut pas avoir deux réservations qui se chevauchent.
- Une machine en maintenance ou indisponible ne peut pas être réservée.
- La date de fin doit être postérieure à la date de début.
- Le contrat est validé après l'enregistrement de la caution.
- La caution est restituée après l'état des lieux de retour; toute retenue reste plafonnée au montant de la caution.

## Technologies envisagées

| Partie | Technologie |
| --- | --- |
| Langage serveur | C# / .NET 8 |
| Application web | ASP.NET Core MVC |
| Accès aux données | Entity Framework Core |
| Base de données | Microsoft SQL Server |
| Interface | HTML5, CSS3 et Bootstrap 5 |
| Calendrier | FullCalendar.js |
| Contrats PDF | QuestPDF |
| Authentification et rôles | ASP.NET Core Identity |
| Tests | xUnit et tests d'intégration |

## Organisation du dépôt

Le cahier des charges fonctionnel et technique sert de référence pour le développement de l'application dans ce dossier de projet.

## Maquettes UI (Figma)

- **Design Figma :** [Maquettes UI BuildTech (Figma)](https://www.figma.com/design/bVphu4Ow5jT6TW7HB7nZpP/Untitled?node-id=1-3&t=Eb1OvrNVdzjivq4N-0)

## Collaboration Git

Chaque membre dispose d'une branche de travail :

- `yahya-sanbati` — Yahya Sanbati
- `aya-hasoune` — Aya Hasoune

Les changements sont développés sur ces branches puis proposés dans une pull request vers `main`. La fusion dans `main` est réservée à Yahya.

## Prochaines étapes

1. Finaliser la conception UML et le modèle de données.
2. Mettre en place l'application ASP.NET Core MVC et la base SQL Server.
3. Développer les fonctionnalités MVP par étapes.
4. Tester les règles de réservation, de calcul des montants et de restitution des cautions.
5. Préparer le guide utilisateur et la présentation finale.
