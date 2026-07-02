# Architecture générale

Cette page décrit l'architecture de BlackBox à haut niveau. Elle ne contient
aucune valeur de configuration ni détail sensible.

## Vue d'ensemble

BlackBox est une application web composée de trois grandes parties :

- un **front-end** installable comme application (PWA) ;
- une **API** qui porte la logique métier ;
- une **base de données** locale au service.

Autour de ce cœur, l'application s'appuie sur des **services externes** pour le
paiement, l'email et les notifications.

```mermaid
flowchart TB
    subgraph Client
        PWA[PWA React / TypeScript]
    end

    subgraph Serveur
        API[API Node / Express]
        DB[(SQLite)]
    end

    subgraph Services externes
        SumUp[SumUp — paiement]
        Brevo[Brevo — emails]
        Push[Web Push — notifications]
    end

    PWA -->|HTTP| API
    API --> DB
    API --> SumUp
    API --> Brevo
    API --> Push
    Push -->|notifications| PWA

    API -. déployé sur .-> Render[(Render)]
    PWA -. servie par .-> Render
```

## Front-end (PWA)

- Interface construite avec **React**, **TypeScript** et **Vite**.
- Fonctionne comme une **Progressive Web App** : installable sur mobile et
  ordinateur, avec un accès rapide depuis l'écran d'accueil.
- Deux espaces distincts : le **portail client** et le **tableau de bord
  administrateur**.

## API (back-end)

- Construite avec **Node.js** et **Express**.
- Porte la logique métier : comptes, véhicules, rendez-vous, créneaux, devis,
  crédits, fidélité, paiements et notifications.
- Sert également le front-end compilé, ce qui simplifie le déploiement.

## Base de données

- **SQLite**, stockée localement sur le service.
- Contient les données métier de l'application.
- Aucune donnée n'est publiée dans ce dépôt vitrine.

## Intégrations externes

- **SumUp** : paiements en ligne, reliés au parcours de réservation et à l'achat
  de crédits.
- **Brevo** : envoi des emails transactionnels (confirmations, rappels, etc.).
- **Web Push** : notifications côté client et côté administrateur.

## Déploiement

- Hébergement sur **Render**.
- Le front-end est compilé puis servi par le serveur ; il n'y a pas de serveur
  front distinct en production.

## Principes retenus

- **Un seul parcours** : réservation, agenda, devis, paiement, fidélité et
  administration réunis dans une même application.
- **Simplicité d'exploitation** : un service unique sert l'API et l'interface.
- **Séparation des rôles** : un espace pour le client, un espace pour le gérant.
