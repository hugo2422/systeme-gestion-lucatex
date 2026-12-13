# Système de gestion d'entreprise — adopté par Lucatex SARL

*Business management system (Java / Spring Boot) that I designed and built, later adopted by Lucatex SARL. The source code is private because the system is used in production; this repository presents the project.*

![Écran de connexion de l'application](docs/ecran-connexion.jpg)

## Le projet

J'ai conçu et développé cette application back-end, puis **Lucatex SARL a décidé de l'adopter comme système de gestion**. Son équipe l'utilise chaque jour pour suivre ses opérations, ses finances et ses rapports.

- **Période :** 2025 — 2026
- **Mon rôle :** conception et développement back-end, de l'analyse des besoins à la maintenance
- **Technologies :** Java · Spring Boot (MVC) · PostgreSQL · SQL · Thymeleaf · HTML/CSS

## Pourquoi le code n'est pas public

Le système est utilisé en production par une entreprise. Publier son code exposerait sa logique métier et ses règles de sécurité. Ce dépôt présente donc le projet, son architecture et ses fonctionnalités, sans le code source. Je peux en faire une démonstration ou en expliquer la conception en entrevue.

## Fonctionnalités

- **Envois d'argent** classiques et Xpress, avec contrôle des limites et archivage mensuel automatique.
- **Modules financiers :** rapports journaliers, transferts de caisse, prêts, primes, retraits et gestion des manquants.
- **Accès par rôle :** authentification, autorisations et tableau de bord dédié pour l'employé, le patron et l'administrateur.
- **Suivi des employés :** performances et calcul automatique des primes.
- **Clientèle :** autocomplétion, historique des transactions et profils clients.
- **Contrôle comptable :** verrouillage des journées, rapports globaux et archivage sécurisé.
- **Déverrouillage ciblé** d'une journée comptable (employé, date, rapport ou type d'opérations), révocable, avec traçabilité complète de l'autorisation : qui l'a accordée, quand, et quand elle a pris fin.
- **Communication interne :** forum entre employés.

## Architecture

```
Navigateur ──► Contrôleurs Spring MVC ──► Services (règles métier, autorisations)
                     │                              │
               Vues Thymeleaf                Repositories ──► PostgreSQL
```

- Séparation entre interfaces (Thymeleaf), logique métier (services) et accès aux données.
- Permissions vérifiées côté serveur selon le rôle de l'utilisateur.
- Règles comptables appliquées dans la couche service : limites d'envoi, verrouillage des journées, archivage.

## En savoir plus

- Étude de cas détaillée : https://www.hugotekeng.com/projects/ops-system
- Portfolio : https://www.hugotekeng.com
