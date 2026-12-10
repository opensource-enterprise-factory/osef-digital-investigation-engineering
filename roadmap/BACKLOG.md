# Backlog opérationnel — 8 Labs

Charges en jours-personne estimatifs, non engagements. Responsable BUILD à nommer ; ADVISE cadrage, OPERATE recette et restauration, revue sécurité indépendante. Aucun déploiement hors lab autorisé.

## DFIR-002 — Chaîne de garde

[Spécification](../labs/DFIR-002.md) | Dépendances : aucune | 4 JP

- [ ] Mandat fictif et registre (1) JP
- [ ] Dataset et empreintes (1) JP
- [ ] Transferts et test altération (1) JP
- [ ] Revue et rapport (1) JP

Recette : 100% des transferts tracés, altération détectée. Preuves : PR IaC, SBOM, rapport, tests et nettoyage. Responsable à attribuer.

## DFIR-006 — Autopsy

[Spécification](../labs/DFIR-006.md) | Dépendances : 002 | 4 JP

- [ ] Choix version/OS et licences (1) JP
- [ ] Image synthétique et hash (1) JP
- [ ] Analyse et vérité terrain (1) JP
- [ ] Rapport et répétition (1) JP

Recette : 10 fichiers attendus retrouvés, hash inchangé. Preuves : PR IaC, SBOM, rapport, tests et nettoyage. Responsable à attribuer.

## DFIR-005 — Timesketch

[Spécification](../labs/DFIR-005.md) | Dépendances : 002 | 5 JP

- [ ] Versions/IaC (2) JP
- [ ] Dataset trois sources (1) JP
- [ ] Normalisation et import (1) JP
- [ ] Recette (1) JP

Recette : chronologie conforme à vérité terrain. Preuves : PR IaC, SBOM, rapport, tests et nettoyage. Responsable à attribuer.

## DFIR-008 — IRIS

[Spécification](../labs/DFIR-008.md) | Dépendances : 002 | 5 JP

- [ ] Version stable et IaC (2) JP
- [ ] Rôles et dossier fictif (1) JP
- [ ] Tests accès et restauration (1) JP
- [ ] Rapport (1) JP

Recette : accès interdit refusé et restauration réussie. Preuves : PR IaC, SBOM, rapport, tests et nettoyage. Responsable à attribuer.

## DFIR-001 — OSDFIR

[Spécification](../labs/DFIR-001.md) | Dépendances : 002,005,008 | 8 JP

- [ ] SBOM et architecture (2) JP
- [ ] Cluster/Helm/GitOps (3) JP
- [ ] Workflow synthétique (1) JP
- [ ] Tests isolement et restauration (1) JP
- [ ] Revue (1) JP

Recette : installation vierge reproductible, preuves intactes. Preuves : PR IaC, SBOM, rapport, tests et nettoyage. Responsable à attribuer.

## DFIR-003 — Fraude simulée

[Spécification](../labs/DFIR-003.md) | Dépendances : 002,005 | 8 JP

- [ ] Schéma et générateur (2) JP
- [ ] Ingestion et corrélation (3) JP
- [ ] Mesures faux positifs (1) JP
- [ ] Rapport et tests (2) JP

Recette : événements injectés retrouvés, erreurs mesurées. Preuves : PR IaC, SBOM, rapport, tests et nettoyage. Responsable à attribuer.

## DFIR-004 — Agents IA

[Spécification](../labs/DFIR-004.md) | Dépendances : 002,005 | 8 JP

- [ ] Modèle de traces (2) JP
- [ ] Simulateur et collecte (3) JP
- [ ] Tests refus et redaction (2) JP
- [ ] Rapport (1) JP

Recette : 100% appels tests corrélés, zéro secret clair. Preuves : PR IaC, SBOM, rapport, tests et nettoyage. Responsable à attribuer.

## DFIR-007 — Mutualisation UEMOA

[Spécification](../labs/DFIR-007.md) | Dépendances : 001,003,004,008 | 12 JP

- [ ] Cartographie juridique (3) JP
- [ ] Architecture/RACI (3) JP
- [ ] Tests isolation (3) JP
- [ ] TCO et revue (3) JP

Recette : zéro fuite inter-tenant en test, avis juridique à obtenir. Preuves : PR IaC, SBOM, rapport, tests et nettoyage. Responsable à attribuer.

Total : 54 JP hors pilotage et aléas. Prévoir 20% de réserve (10,8 JP). Sprints proposés : S1 002/006 ; S2 005/008 ; S3 001 ; S4 003/004 ; S5 007. Durées calendaires selon capacité réelle.


## Extension proposée — 2026-12-09
6 JP maximum non approuvés, issues #4, #3, #8. [Plan](2026-12-09-EXTENSIONS.md). Cumul brut historique annoncé 108 JP, réserve 20% 129,6 JP ; non RAF.

## EXT-DFIR-20261210
4 JP maximum, #4 et #5, 440 000 FCFA. Cumul brut historique annoncé 112 JP, réserve 134,4 JP ; non RAF. [Plan](2026-12-10-EXTENSIONS.md). Mutualisation et approbation requises.
