# Extensions 2026-12-05 — propositions non approuvées

Réutiliser les travaux des 3 et 4 décembre : 5 JP maximum additionnels (à réduire si mutualisation). Hypothèse 100 000 FCFA/JP + 50 000 FCFA infrastructure, soit 550 000 FCFA. Aucun coût réel ni exécution. Dépendances et titulaires à confirmer. ADVISE cadre, BUILD implémente, OPERATE recette, revue indépendante. PR-only et données exclusivement synthétiques.

## DFIR-003 — Fraude logistique et KYB

WATCH-019 | Issue [#7](https://github.com/opensource-enterprise-factory/osef-digital-investigation-engineering/issues/7) | +2 JP | coût Lab 220 000 FCFA.

### Architecture et justification
Générateur Python de commandes, transporteurs, livraisons et règlements fictifs → SQLite local → règles déterministes → rapport JSON et dossier IRIS facultatif. Clés de rapprochement synthétiques, horodatage UTC, manifeste SHA-256. Réutiliser DFIR-003 et son extension KYB ; pas de nouvelle plateforme.

### Prérequis
Linux isolé 2 vCPU/4 Go/20 Go, Python 3.11 maintenu (correctif exact à verrouiller), sqlite3 standard library, données générées, validation de mandat fictif. Ne pas appeler de registre ni de plateforme réelle.

### Tâches et charges
0,5 JP schéma/fixtures ; 0,5 JP rapprochement ; 0,5 JP tests et conservation ; 0,5 JP rapport/revue. Générer 50 commandes dont 5 incohérences injectées et 5 contrôles légitimes proches ; relier pièces par identifiant fictif ; établir une file de revue, pas un verdict automatique.

### IaC et CI
Makefile et environnement local verrouillé, aucun service exposé, CI tests unitaires et rapport JUnit, version Python/dépendances/SBOM en PR. Si conteneur, image non-root épinglée par digest, réseau coupé.

### Tests et recette
5/5 incohérences attendues détectées sur fixture, au plus 1 faux positif parmi 45 commandes normales, empreintes stables, absence d'identifiants réels, contrôle d'accès négatif, répétition sur même seed. Mesures non généralisables.

### Meetup 002
45 min : 10 contexte Europol et KYB, 15 démo commandes/règlements synthétiques, 10 discussion erreurs et preuves, 10 questions et contrôles. Public : transitaires, banques, PSP, responsables achats et fraude. Intervenants potentiels par fonction : responsable sûreté logistique, conformité bancaire, ingénieur data, juriste.

### Offre BUS-003
Pilote de rapprochement des preuves de livraison et paiements : ADVISE diagnostic, BUILD prototype, OPERATE transfert/runbook. Livrables : schéma, tests, rapport d'écarts. Cibles à qualifier : directeur opérations portuaires, DSI transporteur, responsable fraude banque, directeur achats distributeur. SLA proposé J+2 ouvrés pour prise en compte sur 30 jours de garantie corrective ; pas de résolution garantie ni 24/7.
Prix HT 2 400 000 FCFA ; coût direct 1 560 000 (12 JP x 100 000 + 160 000 infra + 200 000 revue/déplacements) ; marge brute 840 000 (35 %), hors fiscalité et frais généraux. Simulation non validée, distincte du coût de développement du Lab. Aucun prospect contacté.

### Normes et compétences
ISO/IEC 27037/27042, recommandations GAFI 10 et 24 selon entité assujettie et droit local. Compétences KYB, SQL, modélisation événementielle, gestion des preuves.

### Upstream
UP-004 : après recette, proposer aux mainteneurs IRIS un exemple de dossier logistique fictif et une grille de provenance ; vérifier issues/PR et LGPL-3.0 ; aucun envoi.

## DFIR-004 — Chronologie d'incident et restauration vérifiée

WATCH-020 | Issue [#8](https://github.com/opensource-enterprise-factory/osef-digital-investigation-engineering/issues/8) | +1 JP | coût Lab 110 000 FCFA.

### Architecture et justification
Simulateur de service fictif → journaux JSONL de disponibilité/identité/audit → timeline UTC → registre de décisions de confinement/restauration → rapport indépendant. Aucune reproduction d'intrusion ou exploitation.

### Prérequis
DFIR-002/005, extension IA déjà proposée, Linux local 2 vCPU/4 Go/20 Go, Python stdlib, jeux synthétiques sans secrets.

### Tâches et charges
0,25 JP générer événements et vérité terrain ; 0,25 JP corrélation et incertitudes ; 0,25 JP tests de restauration et revue ; 0,25 JP rapport. Simuler interruption puis retour du service, vérification de santé, preuve de restauration et hypothèses d'attribution contradictoires.

### IaC et CI
Makefile/CI existants, seed fixé, stockage temporaire privé, versions épinglées, tests sans réseau et revue des changements par PR ; pas de déploiement serveur.

### Tests et recette
12 événements ordonnés correctement ; restauration déclarée seulement après réussite de 3 contrôles fictifs (intégrité, accès, disponibilité) ; une hypothèse d'attribution non étayée reste explicitement indéterminée ; aucun secret en sortie.

### Meetup 003
30 min au Meetup 003 : 10 min incident et prudence d'attribution, 10 min reconstruction et restauration simulée, 10 min débat. Public RSSI, DSI administration, SRE, DPO ; intervenants possibles : responsable CSIRT, juriste, ingénieur fiabilité.

### Offre BUS-004
Diagnostic forensic readiness et exercice de restauration : ADVISE inventaire de logs/mandats, BUILD scénario, OPERATE recette. Cibles : RSSI ministère, DSI organisme public, responsable continuité banque. SLA de prise en compte J+1 ouvré sur 30 jours, pas d'astreinte ni délai de résolution promis.
Prix HT 1 800 000 FCFA ; coût direct 1 170 000 (9 JP x 100 000 + 70 000 infra + 200 000 revue) ; marge brute 630 000 (35 %), hors fiscalité et frais généraux. Simulation non validée, distincte du coût de développement du Lab. Aucun prospect contacté.

### Normes et compétences
NIST SP 800-86, ISO/IEC 27043, ISO 22301 à qualifier ; compétences IR, chronologie, SRE, gestion des incertitudes.

### Upstream
UP-002 : scénario minimal de timeline UTC avec statut d'attribution incertain et preuve de restauration ; vérifier tests existants et licence Apache-2.0 avant proposition.

## DFIR-002 — Qualification ALEAPP et intégrité d'artefacts Android synthétiques

WATCH-021 | Issue [#2](https://github.com/opensource-enterprise-factory/osef-digital-investigation-engineering/issues/2) | +2 JP | coût Lab 220 000 FCFA.

### Architecture et justification
Artefacts de test générés → manifeste et copie de travail en lecture seule → ALEAPP CLI candidat v2026.5.0 → rapport local → comparaison à la vérité terrain. Aucun téléphone, aucune extraction personnelle, aucun service externe.

### Prérequis
Linux isolé compatible avec la distribution choisie (Ubuntu 22.04/glibc selon release), 2 vCPU/4 Go/20 Go hypothétiques, DFIR-002 chaîne de garde, version et SHA-256 de l'asset à vérifier, notices et dépendances à inventorier avant exécution.

### Tâches et charges
0,5 JP qualifier asset et licences ; 0,5 JP créer fixtures compatibles avec deux parseurs documentés ; 0,5 JP tests non-régression et intégrité ; 0,5 JP rapport et revue. CLI privilégiée pour reproductibilité ; interface seulement pour pédagogie. Ne pas désactiver les protections de signature ; privilégier Linux local.

### IaC et CI
Définition d'environnement versionnée, script de vérification d'empreinte avant usage, CI hors réseau après préparation contrôlée, utilisateur sans privilège, entrées lecture seule, sorties temporaires, aucune publication de données brutes. SBOM/notices et pin des dépendances.

### Tests et recette
Deux fixtures supportées à sélectionner au cadrage, résultats attendus reproduits sur 3 runs ; fixture invalide signalée sans faux résultat ; hash des entrées inchangé ; zéro accès réseau pendant analyse ; limites de couverture explicites. Pas de preuve d'absence de compromission.

### Meetup 001
45 min au Meetup 001 : 10 min licences et consentement, 15 min qualification de paquet et analyse de fixtures, 10 min comparaison des résultats, 10 min questions. Public CERT/CSIRT, analystes, universités, DPO ; intervenants potentiels : mainteneur LEAPP, formateur DFIR, DPO.

### Offre BUS-007
Atelier entreprise sur validation d'outils mobiles hors ligne, ADVISE choix licences, BUILD fixtures, OPERATE recette. Cibles : responsable formation CERT, RSSI banque, directeur laboratoire universitaire. SLA J+2 ouvrés pour questions sur supports pendant 15 jours, pas de support opérationnel mobile.
Prix HT 1 000 000 FCFA ; coût direct 650 000 (5 JP x 100 000 + 50 000 infra + 100 000 revue) ; marge brute 350 000 (35 %), hors fiscalité et frais généraux. Simulation non validée, distincte du coût de développement du Lab. Aucun prospect contacté.

### Normes et compétences
ISO/IEC 27037, NIST SP 800-86 ; consentement/base légale et minimisation selon droit local ; compétences Python, licences, tests de parseurs, chaîne de garde.

### Upstream
UP-011 : vérifier tests et issues ALEAPP, préparer fixture fictive pour parser documenté et test de régression ; respecter MIT et licences de fixtures, aucune soumission sans revue.

## Arbitrage
79 JP précédemment proposés + 5 JP = 84 JP avant déduplication détaillée ; 100,8 JP avec réserve de 20 %, hors pilotage. Priorité : DFIR-002 socle puis revue des extensions, pas de lancement parallèle automatique.
