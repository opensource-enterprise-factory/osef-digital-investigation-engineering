# Extensions proposées — 7 décembre 2026

Pas de nouveau Lab parent ; 6 JP maximum et 660 000 FCFA (100 000/JP ingénierie + 10 000/JP infrastructure/réserve technique, hypothèses). Avant arbitrage et mutualisation avec extensions antérieures ; pas de déploiement. Aucun accès aux systèmes du régulateur, données d'entreprise ou personnes. PR-only.

## WATCH-026 / DFIR-007 (#9) — Auditabilité des données de supervision (démonstrateur générique)

### Architecture et justification
Deux institutions fictives émettent des rapports JSON/CSV → validateur Python → registre de provenance SHA-256 et matrice contrôles/risques → dossier de revue et comparaison d'architectures. SQLite local facultatif ; réutiliser DFIR-002/007, pas de connexion aux infrastructures du SGCB.
Python standard library et fichiers structurés limitent les coûts et rendent vérifiables les transformations ; conserver les états non testés et inconnus. Alternative : base relationnelle seulement si la volumétrie le justifie.

### Prérequis et dépendances
Linux local, 2 vCPU/4 Go/20 Go (hypothèse), Python 3.11+ à épingler, Git, dictionnaire fictif, référent audit et revue indépendante ; dépendance au socle DFIR-002. Aucun document bancaire réel.

### Tâches et IaC
- [ ] ADVISE : définir 12 contrôles fictifs, matrice risques et RACI ; comparer trois scénarios (évolution, acquisition, combinaison) — 0,5 JP
- [ ] BUILD : générer 24 rapports fictifs, valider schéma, manifeste, tracer les rejets et exporter les résultats — 1 JP
- [ ] OPERATE : tester réexécution, droits et intégrité, restituer limites et revue indépendante — 0,5 JP

Makefile et CI sur runner éphémère, génération locale, aucune ressource cloud, pas de secret ; environnement reproductible déclaré ; tests unitaires de validation et empreinte, accès refusés et rapport de nettoyage. Livrables de conception uniquement, pas de code exécuté.

### Critères de recette et coût
24 rapports dont 4 anomalies attendues ; détection des 4 anomalies injectées, faux positifs mesurés ; 100 % des résultats traçables ; contrôles non testés distincts des conformes ; export et reconstruction déterministes.

Coût de développement 200 000 FCFA ingénierie + 20 000 FCFA enveloppe technique = 220 000 FCFA ; 2 JP.

### Meetup 004
45 min : 10 min lecture du besoin SupTech ; 15 min démo rapports fictifs ; 10 min comparaison architecture/TCO et limites ; 10 min Q/R.
Directeurs de supervision, DSI, audit interne, responsables données, RSSI des régulateurs et banques. Auditeur SI CISA, architecte data, spécialiste supervision bancaire ; aucun invité confirmé.

### Offre BUS-001
ADVISE cadrage et cartographie de contrôles ; BUILD prototype de provenance générique ; OPERATE revue de recette et rapport, support optionnel. Cibles : SGCB (direction supervision, DSI, audit), COBAC (fonctions homologues à qualifier), banques (audit, conformité, données). Ce prix concerne un diagnostic/pilote générique, jamais le prix de soumission au DAO.
Prix indicatif 1 800 000 FCFA HT ; coût direct 1 170 000 FCFA, dont hypothèse 100 000 FCFA/JP (exemple : 8 JP + 370 000 FCFA frais directs de mission) ; marge brute 630 000 FCFA (35 %). SLA J+2 ouvrés pour prise en compte durant mission et 15 jours post-recette, pas d'astreinte ni garantie de résolution. Cadrage contractuel, coûts et capacité à qualifier ; frais généraux et impôts exclus.

### Upstream, normes, compétences
UP-004 IRIS : proposer, si utile après recette, un modèle de dossier d'audit fictif reliant constats, provenance et validation ; vérifier les issues amont et la licence au tag. Pas de contribution à des systèmes du SGCB.
DAO : ITIL, COBIT, ISO/IEC 27001 et principes de Bâle pertinents. Complément OSEF ISO/IEC 27037 (préservation) ; ne pas présenter un audit de conformité comme acquis.
Audit SI, gouvernance data, architecture, sécurité et résilience, supervision bancaire, rédaction de marchés publics.

Sources : https://www.bceao.int/fr/appels-offres/recrutement-dun-cabinet-pour-la-realisation-dune-mission-daudit-des-outils
https://www.bceao.int/sites/default/files/2026-12/DAO-%20Mission%20daudit%20doutils%20informatiques%20de%20supervision%20du%20SGCB-UMOA%201.pdf

Limites : Source primaire : avis HTML et texte du DAO consultés ; rendu image du PDF indisponible. Pas de vérification complète des pièces administratives, additifs ou admissibilité d'un groupement. OSEF/Africa SCALER : éligibilité non démontrée ; aucun contact, aucune offre déposée. Ne pas confondre démonstrateur DFIR et périmètre contractuel.

## WATCH-027 / DFIR-002 (#2) — Benchmark frugal de provenance d'images synthétiques

### Architecture et justification
Générateur local de fichiers PGM synthétiques → copie source en lecture seule → transformation contrôlée sur copie → manifeste SHA-256 → oracle de vérité terrain → rapport de limites. Réutiliser le benchmark DFRWS de DFIR-002.
Format PGM et Python sans dépendance d'IA : permet de mesurer l'intégrité sans prétendre détecter les deepfakes. Un changement de hash indique une différence de bytes, pas une falsification intentionnelle.

### Prérequis et dépendances
Linux local 2 vCPU/4 Go/20 Go, Python 3.11+ à épingler, Git, testeur indépendant ; aucune image de personne réelle.

### Tâches et IaC
- [ ] BUILD : produire 10 images fictives et 5 copies transformées ; documenter oracle, versions et manifeste — 0,5 JP
- [ ] OPERATE : vérifier trois répétitions, mesurer résultats, écrire note scientifique originale et limites — 0,5 JP

Réutiliser le Makefile et CI DFIR-002 ; générateur déterministe, test de manifeste, artefacts de test synthétiques uniquement, runner sans secret, aucun serveur.

### Critères de recette et coût
10 originaux inchangés ; cinq transformations prévues détectées ; 3 répétitions concordantes ; un cas identique non signalé à tort ; rapport explicite : aucune conclusion d'authenticité ou d'identité.

Coût de développement 100 000 FCFA ingénierie + 10 000 FCFA enveloppe technique = 110 000 FCFA ; 1 JP.

### Meetup 001
30 min : 8 min intégrité versus authenticité ; 12 min démo de copies modifiées ; 5 min limites et reproductibilité ; 5 min Q/R.
Universités, chercheurs, CERT, journalistes spécialisés dans la vérification, responsables formation. Chercheur en traitement du signal, analyste DFIR, juriste ou DPO ; aucun invité confirmé.

### Offre BUS-007
ADVISE limites et protocole ; BUILD atelier reproductible ; OPERATE support pédagogique limité. Cibles : directeurs de laboratoires universitaires, responsables formation CERT, DSI/RSSI, responsables vérification éditoriale. Pas de service d'identification biométrique ni promesse de détection de deepfake.
Prix indicatif 900 000 FCFA HT ; coût direct 585 000 FCFA, dont hypothèse 100 000 FCFA/JP (exemple : 4 JP + 185 000 FCFA frais directs de mission) ; marge brute 315 000 FCFA (35 %). SLA J+2 ouvrés pour prise en compte durant mission et 15 jours post-recette, pas d'astreinte ni garantie de résolution. Cadrage contractuel, coûts et capacité à qualifier ; frais généraux et impôts exclus.

### Upstream, normes, compétences
UP-002 Timesketch : envisager exemple de timeline de provenance de transformations, si le format est pertinent ; sinon publier seulement le protocole OSEF original. Vérifier les issues et l'acceptabilité upstream avant soumission.
ISO/IEC 27037, 27042 ; RFC 3227 ; pas de norme biométrique ni évaluation d'authenticité revendiquée.
Python, expérimentation reproductible, analyse de signal, provenance numérique, interprétation des résultats, rédaction scientifique.

Sources : https://signalprocessingsociety.org/events/2026-ieee-international-workshop-information-forensics-and-security-wifs
https://wifs2026.utt.fr/

Limites : Aucun résultat scientifique, présentation effectivement tenue, accès distant ni publication d'actes confirmé. Pas de nouvel appel à articles ouvert. Ne pas reproduire les articles sans contrôler les droits.

## WATCH-028 / DFIR-005 (#4) — Endpoint Forensic Reliability & Evidence Export

### Architecture et justification
Fixtures d'événements Windows et Linux fictifs et d'exports JSONL/ZIP contrôlés → analyse locale, hors ligne, d'un format d'export Velociraptor → normalisation UTC avec schéma partagé Zeek/Hayabusa → manifeste DFIR-002 → import Timesketch et rapport. Aucun agent ni serveur distant. Si l'outil exact ne supporte pas les fixtures, limiter le test au parseur/export et documenter l'écart.
Velociraptor est candidat en complément de Zeek/Hayabusa pour la collecte endpoint ; pas de nouveau stack. Réutiliser le pipeline de normalisation, comparer export natif à un parseur Python simple ; ne pas activer artefacts de collecte d'identifiants.

### Prérequis et dépendances
VM Linux isolée 2 vCPU/4 Go/20 Go (hypothèse), Git, Python, paquet officiel v0.77.4 vérifié SHA-256/signature si disponible, licence et SBOM, jeu fictif non sensible ; DFIR-002 et DFIR-005. Aucun accès aux postes, comptes, logs ou appareils réels.

### Tâches et IaC
- [ ] ADVISE/BUILD : qualifier licence, version, formats d'export et jeux fictifs — 0,5 JP
- [ ] BUILD : intégrer le parseur de fixtures au pipeline existant ; schéma, UTC et hash — 1,5 JP
- [ ] OPERATE : tests de rejet des entrées corrompues, accès local, répétition et mesure des écarts — 1 JP

Runner de CI isolé, Makefile, verrouillage des versions et empreintes, tests parseur avec données uniquement fictives, fichiers temporaires supprimés, aucun agent déployé ni endpoint contacté.

### Critères de recette et coût
20 événements fictifs dont 3 entrées invalides ; rejet explicite des 3 entrées, aucun événement valide perdu ; timestamps normalisés ; hash source inchangé ; deux exécutions identiques, pas de trafic réseau ni donnée réelle ; pas de validation des contrôles multi-tenant si non testés.

Coût de développement 300 000 FCFA ingénierie + 30 000 FCFA enveloppe technique = 330 000 FCFA ; 3 JP.

### Meetup 005
40 min : 10 min correctifs et modèle de permissions ; 15 min démo import de fixtures ; 10 min test des anomalies et provenance ; 5 min Q/R.
SOC, CERT/CSIRT, RSSI, équipes Windows/Linux, responsables exploitation et audit. Mainteneur Velociraptor ou contributeur, ingénieur SOC, responsable licences OSS ; aucun invité confirmé.

### Offre BUS-006
ADVISE readiness et licences ; BUILD pipeline de preuves endpoint autorisé et tests sur données fictives ; OPERATE restitution et contrôle de régression, support récurrent séparé. Cibles : banques/PSP (RSSI, responsable SOC), opérateurs télécoms (sécurité), administrations (DSI/CERT). Aucun service de surveillance ni collecte sans mandat.
Prix indicatif 2 400 000 FCFA HT ; coût direct 1 560 000 FCFA, dont hypothèse 100 000 FCFA/JP (exemple : 12 JP + 360 000 FCFA frais directs de mission) ; marge brute 840 000 FCFA (35 %). SLA J+2 ouvrés pour prise en compte durant mission et 15 jours post-recette, pas d'astreinte ni garantie de résolution. Cadrage contractuel, coûts et capacité à qualifier ; frais généraux et impôts exclus.

### Upstream, normes, compétences
UP-014 Velociraptor : cas minimal synthétique de validation des formats d'export et documentation des limites, après vérification des issues/PR, CLA et licence ; ne pas soumettre de données d'entreprise. Tests et reproduction requis, aucun envoi.
ISO/IEC 27037, 27042, 27043, NIST SP 800-86, RFC 3227 ; absence d'accréditation.
Linux/Windows, formats JSONL, analyse de traces, normalisation UTC, tests et CI, gestion AGPL et revue sécurité.

Sources : https://github.com/Velocidex/velociraptor/releases/tag/v0.77.4
https://docs.velociraptor.app/announcements/

Limites : Pas d'exploitation, de collecte distante ou d'analyse de postes réels. Licence AGPLv3 du code principal, texte au tag consulté ; documentation CC BY-NC-SA 4.0, CLA à vérifier avant contribution ; dépendances et conditions des paquets à auditer. Ne pas reproduire la documentation dans une offre payante sans droits.

## Go/no-go DAO SGCB (P0 qualification)
- [ ] Vérifier références démontrables de supervision bancaire, statut juridique, assurances, certifications et disponibilité cinq profils ; chef de mission 10 ans minimum ; aucun CV inventé.
- [ ] Vérifier pièces et additifs du DAO, possibilité de groupement/sous-traitance et conflits d'intérêts ; l'avis ne confirme pas l'éligibilité OSEF.
- [ ] Décision interne proposée le 15 décembre ; clarification au plus tard 19 janvier 2027 si autorisée ; dépôt 29 janvier 16 h 30 TU. Aucun contact ni candidature effectués.
- [ ] Comparer quatre superviseurs sur documents publics uniquement ; ne pas reprendre d'informations sensibles. Pas d'audit du code source ou hébergement dans périmètre DAO.
