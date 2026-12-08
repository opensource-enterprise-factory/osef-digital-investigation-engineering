# DFIR-002 — Chaîne de conservation et intégrité des preuves

**Statut : proposé, non exécuté** | **Difficulté :** intermédiaire | **Charge pédagogique indicative :** 2 jours

## Finalité et périmètre
Démontrer une capacité d'investigation défensive dans un environnement expressément autorisé, sans collecte de données personnelles ni accès à un système tiers. Restitution explicite des limites et de la chaîne de preuve.

## Architecture et composants proposés
Station Linux isolée; SHA-256; manifeste JSON signé facultatif; journal append-only en test.

### Justification et alternatives
Les empreintes détectent les altérations mais ne remplacent pas les procédures documentées, les habilitations et les témoignages.

## Prérequis
Équipe mandatée en exercice, fichiers fictifs, stockage hors ligne, scripts Python standard library, registre des intervenants.

## Étapes de réalisation
1. Définir dossier, mandat fictif, habilitations et politique de rétention. 2. Créer l'échantillon synthétique. 3. Calculer SHA-256 à l'acquisition et noter UTC, opérateur, emplacement et méthode. 4. Faire deux transferts documentés. 5. Contrôler le hash et enregistrer tout écart. 6. Créer rapport et contre-vérification indépendante.

## Critères de validation
Trace de chaque transfert; empreintes cohérentes, altération volontaire détectée; tiers capable de reconstruire le parcours; aucun original modifié.

## Mesures et preuves attendues
- README d'installation reproductible et inventaire des dépendances, licences, versions et images, avec SBOM si pertinent.
- Diagramme de flux de données et matrice des autorisations ; résultats des tests, empreintes des données et horodatages UTC.
- Rapport d'investigation distinguant observation, interprétation et incertitude ; procédure de réinitialisation.

## Coûts et risques
Estimer vCPU/RAM, stockage, trafic, heures d'ingénierie et rétention **avant** le test ; aucun coût réel n'a été validé. Risques : divulgation, altération, erreurs d'horloge, défauts de contrôle d'accès, incompréhension juridique.

## Source technique ou institutionnelle
https://www.interpol.int/content/download/13501/file/INTERPOL_DFL_GlobalGuidelinesDigitalForensicsLaboratory.pdf?inLanguage=eng-GB

## Checklist
- [ ] Valider mandat d'exercice, versions/licences et architecture
- [ ] Créer IaC et tests dans une PR
- [ ] Déployer uniquement en environnement isolé
- [ ] Exécuter jeux synthétiques et collecter résultats
- [ ] Relecture sécurité, juridique et documentation

## Extension de veille 2026-12-03
Benchmark reproductible de chaîne de garde (WATCH-012), +3 JP proposés. [Architecture, coûts et recette / programme](../roadmap/2026-12-03-EXTENSIONS.md). Proposition non validée.

## Extension de veille 2026-12-04
Intégrité mémoire et artefacts mobiles consentis, WATCH 016, 018, issue #2, +5 JP proposés. [Spécifications, prérequis, IaC, recette et coûts](../roadmap/2026-12-04-EXTENSIONS.md). Non exécutée, dépendances et charges à arbitrer.

## Extension de veille 2026-12-05 — WATCH-021
Qualification ALEAPP et intégrité d'artefacts Android synthétiques. +2 JP proposés, 220 000 FCFA de coût de développement hypothétique. [Plan détaillé](../roadmap/2026-12-05-EXTENSIONS.md). Réutilisation obligatoire des travaux antérieurs, pas de déploiement ni de validation.


## Extension proposée — 2026-12-06
WATCH 024. Qualification de fiabilité de l'instrumentation sur application pédagogique. Application de démonstration créée par OSEF émettant des événements fictifs → journaux de référence → test de stabilité d'une session d'observation locale sur processus propre → manifeste et rapport de non-régression. Aucun détail de contournement ni application tierce. 3 répétitions ; journal de référence intact ; sessions se terminent proprement ou anomalie documentée ; 0 secret, 0 donnée réelle ; ne pas déclarer une capacité de forensic mobile certifiée. Charge maximale 1 JP, coût de développement 110000 FCFA. [Spécification complète](../roadmap/2026-12-06-EXTENSIONS.md) ; issue #2. Non exécutée.


## Extension proposée — 2026-12-07 — WATCH-027
Benchmark frugal de provenance d'images synthétiques. Générateur local de fichiers PGM synthétiques → copie source en lecture seule → transformation contrôlée sur copie → manifeste SHA-256 → oracle de vérité terrain → rapport de limites. Réutiliser le benchmark DFRWS de DFIR-002.
10 originaux inchangés ; cinq transformations prévues détectées ; 3 répétitions concordantes ; un cas identique non signalé à tort ; rapport explicite : aucune conclusion d'authenticité ou d'identité.
Charge plafond 1 JP, coût indicatif 110 000 FCFA (à mutualiser). Issue #2. [Architecture, tâches IaC, tests, coûts et compétences](../roadmap/2026-12-07-EXTENSIONS.md). Non exécuté.


## Extension proposée — 2026-12-08
WATCH-029 et 027 : qualification des rapports MobSF 4.7.1 (2 JP) et états de provenance C2PA (1 JP), sur fixtures locales ; recette détaillée dans le plan. Total plafond 3 JP/330 000 FCFA. Aucun accès à des téléphones ou applications tiers.
[Plan détaillé](../roadmap/2026-12-08-EXTENSIONS.md). Aucun test exécuté, aucun engagement.
