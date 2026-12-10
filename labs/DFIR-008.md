# DFIR-008 — Gestion collaborative d'investigations avec DFIR-IRIS

**Statut : proposé, non exécuté** | **Difficulté :** intermédiaire | **Charge pédagogique indicative :** 3 jours

## Finalité et périmètre
Démontrer une capacité d'investigation défensive dans un environnement expressément autorisé, sans collecte de données personnelles ni accès à un système tiers. Restitution explicite des limites et de la chaîne de preuve.

## Architecture et composants proposés
DFIR-IRIS; conteneurs isolés; SSO facultatif; jeux d'affaires fictifs.

### Justification et alternatives
La gestion structurée des dossiers sépare observations, hypothèses, pièces et tâches ; vérifier les capacités exactes et la licence de chaque version.

## Prérequis
VM isolée, documentation officielle, administrateur de laboratoire, 3 utilisateurs fictifs, données sans secrets.

## Étapes de réalisation
1. Examiner version, licences et guide de déploiement. 2. Installer en réseau de test. 3. Créer une affaire fictive avec rôles analyste/relecteur. 4. Importer des métadonnées de preuves synthétiques. 5. Journaliser échanges et export. 6. Tester refus d'accès et restauration.

## Critères de validation
Permissions correctement appliquées ; dossier exporté et relu ; historique intelligible ; aucune exposition externe.

## Mesures et preuves attendues
- README d'installation reproductible et inventaire des dépendances, licences, versions et images, avec SBOM si pertinent.
- Diagramme de flux de données et matrice des autorisations ; résultats des tests, empreintes des données et horodatages UTC.
- Rapport d'investigation distinguant observation, interprétation et incertitude ; procédure de réinitialisation.

## Coûts et risques
Estimer vCPU/RAM, stockage, trafic, heures d'ingénierie et rétention **avant** le test ; aucun coût réel n'a été validé. Risques : divulgation, altération, erreurs d'horloge, défauts de contrôle d'accès, incompréhension juridique.

## Source technique ou institutionnelle
https://github.com/dfir-iris/iris-web

## Checklist
- [ ] Valider mandat d'exercice, versions/licences et architecture
- [ ] Créer IaC et tests dans une PR
- [ ] Déployer uniquement en environnement isolé
- [ ] Exécuter jeux synthétiques et collecter résultats
- [ ] Relecture sécurité, juridique et documentation

## EXT-DFIR-20261210
WATCH-035 : workflow eDiscovery synthétique, conservation, double revue et export minimisé. 2 JP / 220 000 FCFA plafond. [Architecture, IaC, étapes et recette](../roadmap/2026-12-10-EXTENSIONS.md). Non exécuté.
