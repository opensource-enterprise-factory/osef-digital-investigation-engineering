# DFIR-007 — Étude de plateforme mutualisée souveraine UEMOA

**Statut : proposé, non exécuté** | **Difficulté :** expert | **Charge pédagogique indicative :** 10 jours

## Finalité et périmètre
Démontrer une capacité d'investigation défensive dans un environnement expressément autorisé, sans collecte de données personnelles ni accès à un système tiers. Restitution explicite des limites et de la chaîne de preuve.

## Architecture et composants proposés
Plan d'architecture multi-tenant; chiffrement; identités fédérées; registre d'audit; stockage souverain; zéro donnée réelle.

### Justification et alternatives
La mutualisation peut réduire les coûts d'expertise mais accroît les exigences de cloisonnement, gouvernance interinstitutionnelle et base légale.

## Prérequis
Mandat d'étude fictif; acteurs simulés banque/CSIRT/justice; classification des données; catalogue des obligations par pays à établir.

## Étapes de réalisation
1. Cartographier les parties prenantes et contraintes juridiques. 2. Rédiger matrice RACI et modèles de partage. 3. Modéliser isolation des dossiers et clés. 4. Tester politiques d'accès avec données fictives. 5. Construire calcul TCO comparatif. 6. Définir exigences de réversibilité et audit.

## Critères de validation
Aucune fuite inter-tenant; habilitations testées; architecture et modèle de gouvernance revus ; TCO avec hypothèses transparentes. Pas d'homologation alléguée.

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
Dossier d'échange interinstitutionnel fictif (WATCH-009/013), +4 JP proposés. [Architecture, coûts et recette / programme](../roadmap/2026-12-03-EXTENSIONS.md). Proposition non validée.
