# DFIR-001 — Plateforme forensique Cloud Native OSDFIR

**Statut : proposé, non exécuté** | **Difficulté :** avancé | **Charge pédagogique indicative :** 5 jours

## Finalité et périmètre
Démontrer une capacité d'investigation défensive dans un environnement expressément autorisé, sans collecte de données personnelles ni accès à un système tiers. Restitution explicite des limites et de la chaîne de preuve.

## Architecture et composants proposés
Kubernetes isolé; Helm; OSDFIR; stockage objet compatible S3 sur environnement d'essai; GitOps Argo CD facultatif.

### Justification et alternatives
Helm fournit une installation déclarative ; Kubernetes facilite isolation et contrôles d'accès ; Timesketch reconstruit les chronologies, OpenRelik orchestre les workflows. Évaluer surcoût K8s face à Docker Compose.

## Prérequis
Cluster de test local (kind/minikube ou équivalent), 8 vCPU/16 Go RAM et 100 Go de stockage comme hypothèse initiale à ajuster, kubectl, Helm, Git, jeux de journaux synthétiques.

## Étapes de réalisation
1. Créer l'inventaire et la politique d'accès du cluster de test. 2. Vérifier chart, licences, digests et besoins CPU/RAM. 3. Installer OSDFIR selon la documentation officielle. 4. Restreindre l'exposition réseau. 5. Générer/importer un jeu de logs fictifs. 6. Exécuter un workflow d'analyse et produire une chronologie. 7. Exporter un rapport, nettoyer l'environnement.

## Critères de validation
Installation reproductible sur cluster vierge; accès non autorisé refusé; empreinte du dataset identique avant/après; chronologie attendue reproduite; suppression du namespace vérifiée.

## Mesures et preuves attendues
- README d'installation reproductible et inventaire des dépendances, licences, versions et images, avec SBOM si pertinent.
- Diagramme de flux de données et matrice des autorisations ; résultats des tests, empreintes des données et horodatages UTC.
- Rapport d'investigation distinguant observation, interprétation et incertitude ; procédure de réinitialisation.

## Coûts et risques
Estimer vCPU/RAM, stockage, trafic, heures d'ingénierie et rétention **avant** le test ; aucun coût réel n'a été validé. Risques : divulgation, altération, erreurs d'horloge, défauts de contrôle d'accès, incompréhension juridique.

## Source technique ou institutionnelle
https://github.com/google/osdfir-infrastructure

## Checklist
- [ ] Valider mandat d'exercice, versions/licences et architecture
- [ ] Créer IaC et tests dans une PR
- [ ] Déployer uniquement en environnement isolé
- [ ] Exécuter jeux synthétiques et collecter résultats
- [ ] Relecture sécurité, juridique et documentation


## Extension proposée — 2026-12-06
WATCH 023. Cloud/Kubernetes forensic readiness — provenance des rapports de posture. Réutiliser les sorties JSON synthétiques du COMP-LAB-004 → collecteur local → manifeste version/framework/provenance → comparateur de rapports → dossier DFIR-001. Pas de scan réel ; un contrôle manuel reste indéterminé tant qu'il n'est pas revu. 12 contrôles comparés ; 3 manuels non convertis en PASS ; détection changement de mapping ; métadonnées source/horodatage/outil complètes ; export sans secrets et empreinte vérifiée. Charge maximale 2 JP, coût de développement 220000 FCFA. [Spécification complète](../roadmap/2026-12-06-EXTENSIONS.md) ; issue #6. Non exécutée.
