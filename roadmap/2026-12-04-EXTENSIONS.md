# Extensions du 4 décembre 2026 — propositions, pas de travaux exécutés

Réutilisation des issues existantes. Coût interne hypothétique 100 000 FCFA/JP + enveloppe infrastructure forfaitaire, pas de devis. Dépendances : DFIR-002 socle validé avant extensions 005/004 ; pour 002, terminer la base et coordonner le benchmark du 03/12. Toute nouvelle charge à arbitrer, pas de double comptage avec les 11 JP de la PR #10. Aucun serveur modifié.

## DFIR-005 — Réseau Zeek et chronologie Windows Hayabusa

WATCH 014, 015 ; issue #4. Charge +6 JP ; coût 660000 FCFA (600000 travail + 60000 enveloppe). Dimensionnement proposé : 4 vCPU / 8 Go / 30 Go; VM ou conteneurs privés.

**Architecture et justification :** PCAP de trafic bénin synthétique → Zeek → JSONL, fixtures EVTX créées dans VM de test → Hayabusa → CSV/JSONL → normalisation UTC et Timesketch facultatif → rapport. Séparer source et copie ; hashes avant/après. MISP optionnel uniquement pour observations sélectionnées, jamais coffre de preuves. Choix local/hors ligne pour réduire coûts, surface d'exposition et préserver provenance ; alternatives à évaluer selon licences et compatibilité.

**Prérequis et étapes :** Inventaire versions/licences et baseline (1 JP); générer PCAP bénin et 20 événements fictifs dont 4719 (1); construire Makefile/Compose versionnés, épingler images par digest après vérification (2); exécuter comparaisons de schémas et test image en lecture seule (1); revue indépendante et rapport (1). Prérequis communs : Git, environnement approuvé, stockage privé, versions et SHA-256 des téléchargements vérifiés, SBOM, règles de licence, relecteur indépendant.

**IaC et recette :** 2 versions Zeek prises en compte selon parc simulé, cible 9.0.2 ou 8.0.12; aucune écoute réseau réelle, pas de PoC exploit; logs DNS/conn/SMB attendus sur fixtures pertinentes, 20 événements comparés à vérité terrain, aucun fichier source modifié, erreurs et écarts documentés; ne pas promettre détection parfaite. Vérifier métrique de pertes uniquement sur simulation bénigne. IaC à écrire sur PR (aucune installation manuelle sur serveur), runner éphémère, pas de secrets dans dépôt public ; tests unitaires/intégration, journal des limites, suppression des données de test.

**Normes et compétences :** NIST SP 800-86; ISO/IEC 27037/27042; compétences réseau, EVTX, JSON, SRE, gestion de versions, Sigma. ADVISE RSSI; BUILD ingénieur DFIR réseau; OPERATE recette.

## DFIR-002 — Intégrité mémoire et artefacts mobiles consentis

WATCH 016, 018 ; issue #2. Charge +5 JP ; coût 550000 FCFA (500000 travail + 50000 enveloppe). Dimensionnement proposé : 4 vCPU / 8 Go / 30 Go; VM jetable, sans données réelles.

**Architecture et justification :** Fixtures binaires synthétiques et manifestes → validation hors ligne des entrées et sorties AVML (tests conversion, pas d'acquisition de mémoire d'hôte) ; archive fictive AndroidQF avec empreintes factices → contrôle schéma/consentement → rapport. MVT seulement si licence validée et consentement explicitement documenté, sinon validateurs génériques sans MVT. Choix local/hors ligne pour réduire coûts, surface d'exposition et préserver provenance ; alternatives à évaluer selon licences et compatibilité.

**Prérequis et étapes :** Cadrage/consentement et versions (1 JP); générer fixtures et cas tronqué/nom collisionné (1); recette reproductible via Makefile et CI sans privilège, réseau coupé après téléchargement contrôlé (1); tester rejet, refus écrasement, archives et SHA-256 invalides (1); revue et nettoyage (1). Prérequis communs : Git, environnement approuvé, stockage privé, versions et SHA-256 des téléchargements vérifiés, SBOM, règles de licence, relecteur indépendant.

**IaC et recette :** Tous cas négatifs prédéfinis rejetés, hash sources identique, pas de données privées ni extraction de téléphone réel ; aucun résultat négatif interprété comme absence de logiciel espion. Si format fixture incompatible, reporter le test sans prétendre l'avoir exécuté. IaC à écrire sur PR (aucune installation manuelle sur serveur), runner éphémère, pas de secrets dans dépôt public ; tests unitaires/intégration, journal des limites, suppression des données de test.

**Normes et compétences :** ISO/IEC 27037, RFC 3227, NIST SP 800-86 ; compétences intégrité, Linux, mobile, confidentialité. BUILD Python/Linux, ADVISE DPO, OPERATE revue indépendante.

## DFIR-004 — Gouvernance de l'investigation d'agents IA

WATCH 017 ; issue #8. Charge +3 JP ; coût 330000 FCFA (300000 travail + 30000 enveloppe). Dimensionnement proposé : 2 vCPU / 4 Go / 20 Go; simulation locale.

**Architecture et justification :** Agent déterministe fictif → traces d'outil minimisées → contrôle mandat et habilitations → dossier synthétique → revue à deux personnes → export limité et registre UTC. Pas d'appel LLM externe ni système policier. Choix local/hors ligne pour réduire coûts, surface d'exposition et préserver provenance ; alternatives à évaluer selon licences et compatibilité.

**Prérequis et étapes :** Modéliser 12 demandes dont 4 hors mandat (1 JP); schéma JSON, politiques et tests CI/Makefile sans réseau (1); revue humaine, rapport et limites juridiques (1). Prérequis communs : Git, environnement approuvé, stockage privé, versions et SHA-256 des téléchargements vérifiés, SBOM, règles de licence, relecteur indépendant.

**IaC et recette :** 4/4 demandes hors mandat refusées, 8 demandes admissibles traitées avec double validation, aucun secret ou identifiant personnel, export sans données hors périmètre ; aucun avis juridique ou homologation implicite. IaC à écrire sur PR (aucune installation manuelle sur serveur), runner éphémère, pas de secrets dans dépôt public ; tests unitaires/intégration, journal des limites, suppression des données de test.

**Normes et compétences :** ISO/IEC 27037/27043, principes de minimisation et contrôle d'accès ; revue juridique locale obligatoire ; ADVISE juriste/DPO, BUILD IA/observabilité, OPERATE sécurité.

Total +14 JP et 1 540 000 FCFA. Réserve et pilotage non inclus.

## Meetups — enrichissements des programmes existants
- 005 (WATCH-014/015) : séquence 60 min à intégrer au programme existant : 10 min correctifs et risques, 15 min démo Zeek sur trafic bénin, 15 min chronologie EVTX fictive, 10 min provenance et pertes de logs, 10 min échanges. Public SOC, CERT, SRE, banques ; intervenants potentiels mainteneur Zeek/Hayabusa, RSSI, ingénieur DFIR. Atelier Zeek Europe 17–18 mars 2027 au CERN, appel ouvert selon newsletter ; échéance de soumission à confirmer. Aucun contact.
- 001 (016/018) : séquence 45 min, 10 min chaîne de garde et consentement, 20 min tests de fichiers synthétiques, 10 min limites, 5 min questions. Public universités, SOC, DPO ; profils analyste mémoire, chercheur mobile, juriste protection données. Pas de démonstration sur appareil réel.
- 003 (017) : séquence 45 min, 15 min gouvernance IA et mandat, 20 min démo de demandes fictives refusées et approuvées, 10 min discussion. Public DSI, RSSI, DPO, régulateurs ; profils chercheur IA, juriste, responsable SOC. Pas d'intervenant confirmé.

## Commercial open source — spécialisation d'offres existantes
Hypothèses HT, sans validation marché. Coût direct estimé = ingénierie + infra + revue/risque ; marge brute = (prix−coût)/prix. Les offres se chevauchent : ne pas additionner comme CA acquis. Aucun contact.

| Offre | Prix FCFA | Coût détaillé FCFA | Marge | SLA indicatif |
|---|---:|---|---:|---|
| BUS-006 pilote de readiness réseau/EVTX | 3 000 000 | 15 JP × 100 000 + 200 000 infra + 250 000 revue = 1 950 000 | 35% | prise en compte J+1 ouvré, recette 15 JP selon capacité |
| BUS-007 atelier intégrité mémoire/mobile consentie (MVT exclu par défaut) | 1 200 000 | 6 JP × 100 000 + 80 000 infra + 100 000 revue = 780 000 | 35% | préparation et support ouvré J+2 |
| BUS-004 diagnostic gouvernance traces IA | 2 000 000 | 10 JP × 100 000 + 100 000 infra + 200 000 revue = 1 300 000 | 35% | prise en compte J+1 ouvré |

ADVISE : cadrage et inventaire ; BUILD : pilote isolé avec tests ; OPERATE : recette et transfert. Prospects par fonction à qualifier, non clients : banques/PSP UEMOA et CEMAC (RSSI, DSI, responsable SOC), opérateurs télécom (responsable sécurité réseau), universités (responsable formation/recherche), CERT nationaux (responsable DFIR), administrations (DPO et responsable audit). Aucun besoin spécifique à une entité affirmé, aucune prospection. Pour AGPL et DRL, revue de conformité avant offre ; ne pas utiliser MVT en service sans validation juridique/consentement. Aucun SLA 24/7 promis.

## Upstream
Voir UP-007 à 010 et extension UP-002. Vérifier issues existantes avant proposition, CLA et licences ; aucune PR externe soumise.

## Référence technique complémentaire, pas nouveauté datée
https://circl.lu/doc/misp/dfir/index.html : guide décrit import d'observations et provenance, distinct du stockage de preuves ; exemples MISP 3.0.0 sur branche de travail, ne pas considérer comme release stable. MISP core AGPL v3 selon https://github.com/MISP/MISP ; modules ont cycles et licences propres. Revoir au moment de l'intégration.
