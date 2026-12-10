# DFIR-005 — Reconstruction chronologique de journaux

**Statut : proposé, non exécuté** | **Difficulté :** intermédiaire | **Charge pédagogique indicative :** 3 jours

## Finalité et périmètre
Démontrer une capacité d'investigation défensive dans un environnement expressément autorisé, sans collecte de données personnelles ni accès à un système tiers. Restitution explicite des limites et de la chaîne de preuve.

## Architecture et composants proposés
Plaso facultatif; Timesketch; CSV/JSONL synthétiques; stockage restreint.

### Justification et alternatives
La normalisation temporelle et les chronologies collaboratives permettent de vérifier la succession des événements plutôt que d'inférer à partir de signalements isolés.

## Prérequis
Docker/Kubernetes de test suivant les docs, jeux de logs synthétiques, horloges UTC et fuseaux documentés.

## Étapes de réalisation
1. Créer 3 sources de logs synthétiques. 2. Documenter schémas et décalages d'horloge. 3. Importer CSV/JSONL. 4. Normaliser temps et identifiants. 5. Étiqueter événements sûrs/incertains. 6. Restituer une timeline et un rapport de limites.

## Critères de validation
Ordre temporel attendu exact après normalisation ; conservation des données d'origine et distinction observé/inféré.

## Mesures et preuves attendues
- README d'installation reproductible et inventaire des dépendances, licences, versions et images, avec SBOM si pertinent.
- Diagramme de flux de données et matrice des autorisations ; résultats des tests, empreintes des données et horodatages UTC.
- Rapport d'investigation distinguant observation, interprétation et incertitude ; procédure de réinitialisation.

## Coûts et risques
Estimer vCPU/RAM, stockage, trafic, heures d'ingénierie et rétention **avant** le test ; aucun coût réel n'a été validé. Risques : divulgation, altération, erreurs d'horloge, défauts de contrôle d'accès, incompréhension juridique.

## Source technique ou institutionnelle
https://github.com/google/timesketch

## Checklist
- [ ] Valider mandat d'exercice, versions/licences et architecture
- [ ] Créer IaC et tests dans une PR
- [ ] Déployer uniquement en environnement isolé
- [ ] Exécuter jeux synthétiques et collecter résultats
- [ ] Relecture sécurité, juridique et documentation

## Extension de veille 2026-12-04
Réseau Zeek et chronologie Windows Hayabusa, WATCH 014, 015, issue #4, +6 JP proposés. [Spécifications, prérequis, IaC, recette et coûts](../roadmap/2026-12-04-EXTENSIONS.md). Non exécutée, dépendances et charges à arbitrer.


## Extension proposée — 2026-12-07 — WATCH-028
Endpoint Forensic Reliability & Evidence Export. Fixtures d'événements Windows et Linux fictifs et d'exports JSONL/ZIP contrôlés → analyse locale, hors ligne, d'un format d'export Velociraptor → normalisation UTC avec schéma partagé Zeek/Hayabusa → manifeste DFIR-002 → import Timesketch et rapport. Aucun agent ni serveur distant. Si l'outil exact ne supporte pas les fixtures, limiter le test au parseur/export et documenter l'écart.
20 événements fictifs dont 3 entrées invalides ; rejet explicite des 3 entrées, aucun événement valide perdu ; timestamps normalisés ; hash source inchangé ; deux exécutions identiques, pas de trafic réseau ni donnée réelle ; pas de validation des contrôles multi-tenant si non testés.
Charge plafond 3 JP, coût indicatif 330 000 FCFA (à mutualiser). Issue #4. [Architecture, tâches IaC, tests, coûts et compétences](../roadmap/2026-12-07-EXTENSIONS.md). Non exécuté.


## Extension proposée — 2026-12-09
WATCH-031 : Preuves incident messagerie, 24 événements fictifs, contrôle de statut d'atténuation sans Exchange réel. 2 JP / 220 000 FCFA maximum, mutualisation obligatoire. [Plan détaillé](../roadmap/2026-12-09-EXTENSIONS.md). Non exécuté.

## EXT-DFIR-20261210
WATCH-034 : assurance transfert et reprise sur archives fictives locales, 2 JP / 220 000 FCFA plafond. [Architecture, IaC, étapes et recette](../roadmap/2026-12-10-EXTENSIONS.md). Non exécuté.
