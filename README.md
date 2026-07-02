# BlackBox

BlackBox est une application web (PWA) qui réunit la réservation, la fidélité et
l'administration quotidienne d'un professionnel du detailing automobile dans un
seul outil, côté client comme côté gérant.

> Étude de cas publique — le code source et les données restent privés.

![Portail BlackBox — page d'entrée et création de compte client, aux couleurs de l'enseigne Bryan Cars](docs/screenshots/client-entry.png)

<sub>Page d'entrée du portail : présentation de l'offre et création de compte client, côté public.</sub>

## Le problème

Un professionnel du detailing automobile doit suivre au quotidien ses clients,
leurs véhicules, les rendez-vous, les devis, les paiements et la fidélité.

Le projet a été conçu pour réunir dans une même application les principaux
besoins administratifs du professionnel : clients, véhicules, rendez-vous,
devis, paiements et fidélité. L'objectif était de réduire les manipulations
dispersées et d'offrir un parcours cohérent, côté client comme côté
administrateur.

## La solution

BlackBox propose un parcours continu, de la première réservation jusqu'au suivi
de la fidélité.

Le client dispose d'un portail personnel pour réserver, payer et suivre ses
avantages. Le professionnel dispose d'un tableau de bord pour piloter son
activité au même endroit.

L'application est installable comme une application mobile (PWA) et fonctionne
aussi bien sur téléphone que sur ordinateur.

![Accueil du portail client, avec accès rapide à la prise de rendez-vous et au statut du compte](docs/screenshots/client-home.png)

<sub>Accueil du portail client : prise de rendez-vous en un geste, prochain passage et statut du compte réunis.</sub>

## Parcours client

1. Création du compte client.
2. Demande de devis ou choix d'une prestation.
3. Réservation d'un créneau disponible.
4. Paiement en ligne ou utilisation de crédits prépayés.
5. Confirmation, puis rappels automatiques avant le rendez-vous.
6. Suivi de la fidélité et des récompenses.

Le client choisit d'abord un jour et une demi-journée libre dans le calendrier de
réservation.

![Calendrier de réservation client, avec les demi-journées libres de la semaine](docs/screenshots/booking-calendar.png)

<sub>Calendrier de réservation : sélection d'une demi-journée libre sur la semaine.</sub>

Il précise ensuite le véhicule, le lieu, l'horaire et, si besoin, une demande
particulière avec photos. Ces deux vues forment un même formulaire vertical.

<p align="center">
  <img src="docs/screenshots/booking-request-top.png" width="46%" alt="Formulaire de demande de rendez-vous — choix du véhicule, du lieu et de l'horaire">
  &nbsp;&nbsp;
  <img src="docs/screenshots/booking-request-bottom.png" width="46%" alt="Formulaire de demande de rendez-vous — demande particulière et ajout de photos">
</p>

<sub>Demande de rendez-vous : véhicule, lieu et horaire (à gauche) ; précisions et photos avant envoi (à droite).</sub>

Pour un besoin à chiffrer, le client peut aussi envoyer une demande de devis avec
description et photos ; il suit ses crédits et récompenses dans l'espace fidélité.

<p align="center">
  <img src="docs/screenshots/quote-request.png" width="46%" alt="Formulaire de demande de devis avec description et ajout de photos">
  &nbsp;&nbsp;
  <img src="docs/screenshots/rewards.png" width="46%" alt="Espace fidélité client avec les récompenses à débloquer en crédits">
</p>

<sub>À gauche, la demande de devis avec photos ; à droite, la boutique de fidélité et ses récompenses.</sub>

## Espace administrateur

Le tableau de bord réunit toute l'activité au même endroit : demandes à traiter,
prestations à réaliser, clients et suivi.

![Tableau de bord administrateur — vue d'ensemble de l'activité et sections de travail](docs/screenshots/admin-dashboard.png)

<sub>Hall administrateur : vue rapide de l'activité (agenda, livraison, clients) et accès aux sections de gestion.</sub>

- **Agenda** : reçoit les nouvelles demandes de rendez-vous ; l'administrateur y
  **valide le tarif** puis planifie et confirme le rendez-vous.
- **Livraison** : regroupe les **prestations confirmées à réaliser**, la file des
  rendez-vous à traiter jusqu'à ce qu'ils soient marqués comme effectués.
- **Clients et véhicules** : fiches centralisées.
- **Devis** : demandes reçues, avec photos, et validation.
- **Paiements** : encaissements via le prestataire de paiement.
- **Notifications** : rappels et alertes envoyés au bon moment.

Le traitement d'une demande suit un parcours clair : une demande cliente arrive
dans l'**Agenda**, l'administrateur vérifie et valide le tarif, le rendez-vous est
confirmé puis passe dans la file **Livraison** (prestations confirmées à
réaliser), et il est enfin marqué comme effectué une fois la prestation terminée.

![Workflow administrateur d'un rendez-vous — choix de la demande à gauche, traitement et validation à droite](docs/screenshots/admin-workflow.png)

<sub>Traitement d'un rendez-vous : à gauche la liste des demandes confirmées, à droite la validation et le passage en « effectué ».</sub>

## Fonctionnalités principales

- **Réservation en ligne** : le client choisit son créneau sans échange manuel.
- **Devis avec photos** : le client décrit son besoin et joint des images, le
  professionnel répond avec un tarif clair.
- **Crédits prépayés** : achat à l'avance et utilisation au fil des prestations.
- **Programme de fidélité** : récompenses qui encouragent le retour des clients.
- **Rappels automatiques** : moins d'oublis et de rendez-vous manqués.
- **Paiement intégré** : encaissement en ligne relié au parcours de réservation.
- **Tableau de bord unifié** : toute l'activité gérée depuis un seul endroit.
- **Application installable (PWA)** : accès rapide sur mobile et ordinateur.

## Utilisation réelle

- Produit **déployé en production**.
- **Utilisé par une véritable entreprise** de detailing automobile.
- Des **comptes clients et des réservations réelles** ont déjà été créés, et un
  **paiement réel** a déjà été traité avec la plateforme.

## Rôle de Lucas

Lucas a porté ce produit de bout en bout :

- compréhension du besoin métier ;
- définition du périmètre du produit ;
- conception des parcours client et administrateur ;
- décisions fonctionnelles ;
- pilotage de l'implémentation assistée par des agents IA ;
- tests des parcours de bout en bout ;
- identification des problèmes et pilotage de leurs corrections ;
- déploiement et suivi ;
- itérations à partir des retours réels.

## Principal défi

La difficulté n'était pas une fonctionnalité isolée, mais leur **cohérence
d'ensemble** : réunir dans un seul parcours fluide la réservation, l'agenda, les
devis, le paiement, la fidélité et l'administration, sans que le professionnel ni
le client aient à jongler entre plusieurs outils.

## Fonctionnement général

```mermaid
flowchart LR
    A[Portail client / PWA] --> B[API Express]
    B --> C[(SQLite)]
    B --> D[SumUp]
    B --> E[Brevo]
    B --> F[Web Push]
```

Le portail client (PWA) communique avec une API Express, qui s'appuie sur une
base SQLite et se connecte à des services externes pour le paiement (SumUp), les
emails (Brevo) et les notifications (Web Push).

## Technologies utilisées dans le produit

Technologies présentes dans le produit :
React, TypeScript, Vite, Node.js, Express, SQLite, SumUp, Brevo, Web Push,
Render, PWA.

## Captures et démonstration

Les captures présentées ci-dessus sont regroupées dans
[`docs/screenshots/`](docs/screenshots/). Elles couvrent le parcours client
(entrée, accueil, réservation, devis, fidélité) et l'espace administrateur
(tableau de bord et traitement des rendez-vous).

> Les captures publiées ont été anonymisées afin de protéger les données du client
> et de ses utilisateurs.

## État actuel

Le produit est **en production** et continue d'évoluer au fil des retours
d'usage.

## Confidentialité

Ce dépôt est une **étude de cas publique**. Le code source de l'application, la
base de données, les données clients et les informations de l'entreprise cliente
restent **privés** et ne figurent pas ici.
