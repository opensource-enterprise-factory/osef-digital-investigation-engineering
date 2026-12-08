# DFIR-003 — Investigation défensive de fraude interbancaire simulée

**Statut : proposé, non exécuté** | **Difficulté :** avancé | **Charge pédagogique indicative :** 5 jours

## Finalité et périmètre
Démontrer une capacité d'investigation défensive dans un environnement expressément autorisé, sans collecte de données personnelles ni accès à un système tiers. Restitution explicite des limites et de la chaîne de preuve.

## Architecture et composants proposés
Générateur de virements fictifs; journaux applicatifs de prestataire; PostgreSQL; moteur de corrélation Python; Timesketch facultatif.

### Justification et alternatives
Relier événements métiers et techniques avec horodatage normalisé aide l'enquête ; PostgreSQL et Python limitent les prérequis et facilitent l'audit.

## Prérequis
VM test, Python 3, PostgreSQL, transactions strictement synthétiques, typologie de fraude documentée, règles d'accès par rôles.

## Étapes de réalisation
1. Définir scénario de virements fictifs et clés de corrélation. 2. Générer comptes et transferts non réels. 3. Produire logs de session, autorisation et exécution. 4. Ingest et normaliser horodatages UTC. 5. Repérer écarts de validation et transactions anormales. 6. Produire timeline et dossier de faits sans accusation.

## Critères de validation
Les événements attendus sont retrouvés avec lien aux journaux; faux positifs quantifiés; piste d'audit exportable; aucune donnée bancaire réelle.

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

## Extension de veille 2026-12-03
Rapprochement KYB/factures/paiements fictifs (WATCH-010/011), +4 JP proposés. [Architecture, coûts et recette / programme](../roadmap/2026-12-03-EXTENSIONS.md). Proposition non validée.

## Extension de veille 2026-12-05 — WATCH-019
Fraude logistique et KYB. +2 JP proposés, 220 000 FCFA de coût de développement hypothétique. [Plan détaillé](../roadmap/2026-12-05-EXTENSIONS.md). Réutilisation obligatoire des travaux antérieurs, pas de déploiement ni de validation.


## Extension proposée — 2026-12-06
WATCH 022, 025. Actifs virtuels — dossier AML/KYB synthétique. Générateur Python de 60 transactions et 12 sociétés/PSAV fictifs → fichiers CSV/JSON locaux → graphe relationnel SQL (SQLite) → règles documentées → dossier IRIS fictif ou export JSON et registre SHA-256. Aucun réseau blockchain réel ni donnée d'identité. 60 transactions reproductibles ; 6 incohérences attendues identifiées ou écarts expliqués ; précision/rappel calculés ; 0 identité réelle ; aucun rattachement automatique à une personne ; hash avant/après identique ; export rejeté sans mandat. Charge maximale 3 JP, coût de développement 330000 FCFA. [Spécification complète](../roadmap/2026-12-06-EXTENSIONS.md) ; issue #7. Non exécutée.


## Extension proposée — 2026-12-08
WATCH-027 : exercice de minimisation des échanges AML sur données fictives, mesure des faux rapprochements et des attributs échangés. Pas de protocole cryptographique validé ni de données bancaires. 1 JP/110 000 FCFA.
[Plan détaillé](../roadmap/2026-12-08-EXTENSIONS.md). Aucun test exécuté, aucun engagement.
