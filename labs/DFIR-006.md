# DFIR-006 — Analyse d'image disque synthétique avec Autopsy

**Statut : proposé, non exécuté** | **Difficulté :** débutant | **Charge pédagogique indicative :** 2 jours

## Finalité et périmètre
Démontrer une capacité d'investigation défensive dans un environnement expressément autorisé, sans collecte de données personnelles ni accès à un système tiers. Restitution explicite des limites et de la chaîne de preuve.

## Architecture et composants proposés
Autopsy; Sleuth Kit; image disque de laboratoire créée pour l'exercice.

### Justification et alternatives
Autopsy propose une interface pédagogique et Sleuth Kit permet l'examen forensique ; la copie source reste en lecture seule.

## Prérequis
Station de test, image de disque fictive sans données de tiers, espace disque au moins double de la taille de l'image, empreintes SHA-256.

## Étapes de réalisation
1. Préparer une image contenant 10 fichiers factices et horodatages connus. 2. Calculer le hash et figer la copie source. 3. Créer une affaire de test et importer la copie. 4. Identifier les artefacts et leurs métadonnées. 5. Comparer avec la vérité terrain. 6. Générer un rapport et nettoyer.

## Critères de validation
Fichiers et métadonnées attendus détectés; hash source inchangé; procédure reproductible et rapport sans donnée personnelle.

## Mesures et preuves attendues
- README d'installation reproductible et inventaire des dépendances, licences, versions et images, avec SBOM si pertinent.
- Diagramme de flux de données et matrice des autorisations ; résultats des tests, empreintes des données et horodatages UTC.
- Rapport d'investigation distinguant observation, interprétation et incertitude ; procédure de réinitialisation.

## Coûts et risques
Estimer vCPU/RAM, stockage, trafic, heures d'ingénierie et rétention **avant** le test ; aucun coût réel n'a été validé. Risques : divulgation, altération, erreurs d'horloge, défauts de contrôle d'accès, incompréhension juridique.

## Source technique ou institutionnelle
https://www.autopsy.com/

## Checklist
- [ ] Valider mandat d'exercice, versions/licences et architecture
- [ ] Créer IaC et tests dans une PR
- [ ] Déployer uniquement en environnement isolé
- [ ] Exécuter jeux synthétiques et collecter résultats
- [ ] Relecture sécurité, juridique et documentation


## Extension proposée — 2026-12-08
WATCH-030 : qualification des exports FQLite 5.41 sur base SQLite synthétique, lecture seule, oracle SQLite et comparaison des rapports. Pas de MCP, déchiffrement ni données tierces. 2 JP/220 000 FCFA.
[Plan détaillé](../roadmap/2026-12-08-EXTENSIONS.md). Aucun test exécuté, aucun engagement.


## Extension proposée — 2026-12-09
WATCH-032 : Fiabilité export Crush, fixture SQLite mutualisée, oracle indépendant. 2 JP / 220 000 FCFA maximum, mutualisation obligatoire. [Plan détaillé](../roadmap/2026-12-09-EXTENSIONS.md). Non exécuté.
