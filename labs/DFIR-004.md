# DFIR-004 — Journalisation et investigation d'agents IA

**Statut : proposé, non exécuté** | **Difficulté :** expert | **Charge pédagogique indicative :** 5 jours

## Finalité et périmètre
Démontrer une capacité d'investigation défensive dans un environnement expressément autorisé, sans collecte de données personnelles ni accès à un système tiers. Restitution explicite des limites et de la chaîne de preuve.

## Architecture et composants proposés
Agent local factice; simulateur d'outils; OpenTelemetry; stockage de traces; analyse Python.

### Justification et alternatives
La traçabilité des appels outils, identités, décisions et permissions soutient l'investigation ; aucun modèle réel ni service externe n'est nécessaire pour les tests initiaux.

## Prérequis
Machine isolée, agent déterministe simulé, traces synthétiques, schéma d'identités, test des accès, tableau des permissions.

## Étapes de réalisation
1. Dessiner la chaîne utilisateur-agent-outils. 2. Définir identifiants de corrélation, horodatages et classification. 3. Simuler demandes normales et tentatives interdites. 4. Capturer les appels et refus, en masquant les secrets. 5. Reconstituer une session depuis ses traces. 6. Évaluer conservation et suppression.

## Critères de validation
100 % des appels de test corrélables ; tentative non autorisée bloquée et journalisée ; aucun secret en clair ; reconstruction fidèle de la session.

## Mesures et preuves attendues
- README d'installation reproductible et inventaire des dépendances, licences, versions et images, avec SBOM si pertinent.
- Diagramme de flux de données et matrice des autorisations ; résultats des tests, empreintes des données et horodatages UTC.
- Rapport d'investigation distinguant observation, interprétation et incertitude ; procédure de réinitialisation.

## Coûts et risques
Estimer vCPU/RAM, stockage, trafic, heures d'ingénierie et rétention **avant** le test ; aucun coût réel n'a été validé. Risques : divulgation, altération, erreurs d'horloge, défauts de contrôle d'accès, incompréhension juridique.

## Source technique ou institutionnelle
https://cert.europa.eu/publications/threat-intelligence/cb26-12/

## Checklist
- [ ] Valider mandat d'exercice, versions/licences et architecture
- [ ] Créer IaC et tests dans une PR
- [ ] Déployer uniquement en environnement isolé
- [ ] Exécuter jeux synthétiques et collecter résultats
- [ ] Relecture sécurité, juridique et documentation

## Extension de veille 2026-12-04
Gouvernance de l'investigation d'agents IA, WATCH 017, issue #8, +3 JP proposés. [Spécifications, prérequis, IaC, recette et coûts](../roadmap/2026-12-04-EXTENSIONS.md). Non exécutée, dépendances et charges à arbitrer.

## Extension de veille 2026-12-05 — WATCH-020
Chronologie d'incident et restauration vérifiée. +1 JP proposés, 110 000 FCFA de coût de développement hypothétique. [Plan détaillé](../roadmap/2026-12-05-EXTENSIONS.md). Réutilisation obligatoire des travaux antérieurs, pas de déploiement ni de validation.


## Extension proposée — 2026-12-09
WATCH-033 : Reconstruction de dossiers IA par version, démo locale IRMind sans réseau. 2 JP / 220 000 FCFA maximum, mutualisation obligatoire. [Plan détaillé](../roadmap/2026-12-09-EXTENSIONS.md). Non exécuté.
