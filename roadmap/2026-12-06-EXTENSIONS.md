# Extensions du 6 décembre 2026

Propositions à approuver, non exécutées. Dédupliquer avec extensions des 3–5 décembre, 100 000 FCFA/JP + 10 000 FCFA/JP infrastructure (hypothèses internes, non cotations). Charges hors pilotage et réserve. Prix HT indicatifs, marge brute avant frais généraux. Aucun SLA contractuel, aucun prospect ni mainteneur contacté. Cibles par fonction = hypothèses, pas besoins confirmés. Aucun système tiers ou donnée personnelle.

## DFIR-003 — Actifs virtuels — dossier AML/KYB synthétique

WATCH 022, 025 ; issue #7. Charge brute 3 JP, coût de développement 330 000 FCFA (3 JP × 100 000 + 30000 infrastructure). Responsables proposés : ADVISE spécialiste AML/juriste, BUILD data engineer, OPERATE relecteur DFIR. Titulaires non affectés.

### Architecture / justification / prérequis
Générateur Python de 60 transactions et 12 sociétés/PSAV fictifs → fichiers CSV/JSON locaux → graphe relationnel SQL (SQLite) → règles documentées → dossier IRIS fictif ou export JSON et registre SHA-256. Aucun réseau blockchain réel ni donnée d'identité.
Python/SQLite diminuent le coût et rendent les calculs auditables ; IRIS réutilise la gestion de dossier déjà prévue. Les contrôles de risque ne sont pas des preuves de culpabilité.
DFIR-002 et DFIR-005 ; Linux, 2 vCPU/4 Go/20 Go estimatifs ; Python 3.11+ ; mandat fictif et grille réglementaire locale à faire valider par juriste. SQLite public domain selon https://www.sqlite.org/copyright.html (à revérifier lors du pinning).

### Étapes / IaC / recette
(1 JP) Concevoir modèle d'entités, transactions et provenance, 6 incohérences injectées et vérité terrain. (1 JP) Écrire générateur, règles de rapprochement et export minimal. (1 JP) Tests, mesure précision/rappel, revue juridique des limites et rapport.
IaC/CI prévue : Makefile + environnement Python verrouillé et CI sur fixtures ; si IRIS retenu, réutiliser Compose de DFIR-008 avec digests, aucun service exposé. Pas d'API publique ni accès portefeuille.
Tests et critères : 60 transactions reproductibles ; 6 incohérences attendues identifiées ou écarts expliqués ; précision/rappel calculés ; 0 identité réelle ; aucun rattachement automatique à une personne ; hash avant/après identique ; export rejeté sans mandat.
Livrables : PR revue, inventaire versions et licences, résultats reproductibles, rapport et procédure de nettoyage.

### Meetup 002
45 min : 10 enjeux GIABA et GAFI 15 ; 15 démonstration rapprochement fictif ; 10 limites d'attribution et gouvernance ; 10 échanges. Public : CENTIF, ANIF, banques, PSP/PSAV autorisés, superviseurs. Intervenants à qualifier : responsable AML, juriste régional, ingénieur données. Aucun intervenant confirmé.

### BUS-003
ADVISE diagnostic des contrôles et modèle de preuve ; BUILD pilote sur données synthétiques ; OPERATE revue et rapport mensuels en option, non inclus. Cibles : superviseur (directeur supervision), banque (responsable AML/fraude), PSP (RSSI/conformité), PSAV (responsable conformité, uniquement si autorisé). Aucun besoin individuel confirmé.
Prix HT pilote/atelier 2 500 000 FCFA ; coût direct 1 625 000 FCFA (hypothèse 65% à confirmer via charge réelle et frais), marge brute 875 000 FCFA (35%). SLA proposé : prise en compte J+1 ouvré pendant mission, restitution selon SOW validé ; pas d'astreinte 24/7 ni délai de résolution garanti. OPERATE hors forfait à chiffrer.

### Normes / compétences / upstream
GAFI 10/15/24/40 selon applicabilité ; ISO/IEC 27037/27042 ; règles locales à vérifier. Compétences : ADVISE spécialiste AML/juriste, BUILD data engineer, OPERATE relecteur DFIR. Git, protection des preuves, tests et documentation. UP-004 IRIS : exemple de dossier fictif exportable, minimisé ; réutiliser UP-004, vérifier issues upstream avant soumission. Aucun envoi externe.

## DFIR-001 — Cloud/Kubernetes forensic readiness — provenance des rapports de posture

WATCH 023 ; issue #6. Charge brute 2 JP, coût de développement 220 000 FCFA (2 JP × 100 000 + 20000 infrastructure). Responsables proposés : ADVISE architecte cloud/compliance, BUILD Platform Engineer, OPERATE SRE/relecteur DFIR. Titulaires non affectés.

### Architecture / justification / prérequis
Réutiliser les sorties JSON synthétiques du COMP-LAB-004 → collecteur local → manifeste version/framework/provenance → comparateur de rapports → dossier DFIR-001. Pas de scan réel ; un contrôle manuel reste indéterminé tant qu'il n'est pas revu.
Prowler déjà retenu par Compliance Engineering ; aucune duplication du scanner, du cursus, de l'offre compliance ni de sa contribution. Comparer snapshots et mapper les états permet de conserver les écarts de couverture et l'historique.
DFIR-002, 005, 008 ; coordination COMP-LAB-004 #17 ; Linux 2 vCPU/4 Go pour fixtures, cluster local optionnel ; Prowler 5.54.0 en candidat, vérification tag/digest/licence avant test.

### Étapes / IaC / recette
(1 JP) Construire deux sorties fictives avant/après, 12 contrôles dont 3 manuels ; schéma provenance et diff. (1 JP) Tests, revue croisée Compliance/DFIR, documenter écarts de couverture et procédure de préservation.
IaC/CI prévue : Réutiliser pipeline et IaC Compliance ; CI Python hors ligne, fixtures versionnées, digest et SBOM si exécutable utilisé, droits lecture seule, pas de credentials cloud.
Tests et critères : 12 contrôles comparés ; 3 manuels non convertis en PASS ; détection changement de mapping ; métadonnées source/horodatage/outil complètes ; export sans secrets et empreinte vérifiée.
Livrables : PR revue, inventaire versions et licences, résultats reproductibles, rapport et procédure de nettoyage.

### Meetup 005
40 min : 10 évolution CIS et limites ; 15 comparaison de rapports ; 10 collecte et intégrité ; 5 questions. Public DSI, RSSI, SRE, audit. Intervenants à qualifier : référent COMP, ingénieur plateforme, auditeur. Aucun intervenant confirmé.

### BUS-006
ADVISE revue de préparation forensique ; BUILD normalisation des preuves et snapshots ; OPERATE revue périodique optionnelle. Cibles DSI/RSSI banque, opérateur cloud, administration ; directeur audit. Coordonner avec COMP-OFFER-006 #32, pas de nouvelle offre cloud concurrente.
Prix HT pilote/atelier 1 800 000 FCFA ; coût direct 1 170 000 FCFA (hypothèse 65% à confirmer via charge réelle et frais), marge brute 630 000 FCFA (35%). SLA proposé : prise en compte J+1 ouvré pendant mission, restitution selon SOW validé ; pas d'astreinte 24/7 ni délai de résolution garanti. OPERATE hors forfait à chiffrer.

### Normes / compétences / upstream
ISO/IEC 27037, NIST SP 800-86, CIS AWS/Kubernetes selon version ; ne pas reproduire le texte des benchmarks sans licence. Compétences : ADVISE architecte cloud/compliance, BUILD Platform Engineer, OPERATE SRE/relecteur DFIR. Git, protection des preuves, tests et documentation. UP-012 est une fiche de liaison vers COMP-UPSTREAM-006 #41 ; proposer tests de provenance et compatibilité, via l'équipe Compliance uniquement. Aucun envoi externe.

## DFIR-002 — Qualification de fiabilité de l'instrumentation sur application pédagogique

WATCH 024 ; issue #2. Charge brute 1 JP, coût de développement 110 000 FCFA (1 JP × 100 000 + 10000 infrastructure). Responsables proposés : BUILD ingénieur tests Linux, OPERATE relecteur intégrité, ADVISE référent licences. Titulaires non affectés.

### Architecture / justification / prérequis
Application de démonstration créée par OSEF émettant des événements fictifs → journaux de référence → test de stabilité d'une session d'observation locale sur processus propre → manifeste et rapport de non-régression. Aucun détail de contournement ni application tierce.
La comparaison avec un journal de référence permet d'évaluer l'effet observateur et la reproductibilité ; Frida reste candidat optionnel, journal natif comme référence.
DFIR-002 ; VM Linux isolée 2 vCPU/4 Go, application propriétaire du Lab sans données réelles, Frida 17.31.0 candidat ; vérifier empreintes, licences et versions compatibles.

### Étapes / IaC / recette
(0,5 JP) Préparer fixture, version/digest, oracle et scénario d'arrêt normal. (0,5 JP) Trois répétitions, documenter crashes ou écarts, empreintes, nettoyage. Aucun accès tiers ni modification de comportement.
IaC/CI prévue : Makefile et CI de fixtures sans accès à appareils ; image épinglée après revue, réseau fermé à l'exécution. Aucun privilège excessif, secrets ni instrumentation de production.
Tests et critères : 3 répétitions ; journal de référence intact ; sessions se terminent proprement ou anomalie documentée ; 0 secret, 0 donnée réelle ; ne pas déclarer une capacité de forensic mobile certifiée.
Livrables : PR revue, inventaire versions et licences, résultats reproductibles, rapport et procédure de nettoyage.

### Meetup 001
30 min : 8 min limites de l'instrumentation ; 12 min démonstration de journaux et oracle d'une app fictive ; 5 min licences ; 5 min Q/R. Public ingénieurs DFIR, QA, chercheurs ; intervenants à qualifier : développeur de test, référent forensic, juriste. Aucun intervenant confirmé.

### BUS-007
ADVISE cadrage ; BUILD atelier de reproductibilité sur application pédagogique ; OPERATE restitution et support pédagogique optionnel. Cibles universités (responsable laboratoire), CERT (responsable formation), équipes QA/RSSI. Aucun service d'intrusion ou de surveillance.
Prix HT pilote/atelier 900 000 FCFA ; coût direct 585 000 FCFA (hypothèse 65% à confirmer via charge réelle et frais), marge brute 315 000 FCFA (35%). SLA proposé : prise en compte J+1 ouvré pendant mission, restitution selon SOW validé ; pas d'astreinte 24/7 ni délai de résolution garanti. OPERATE hors forfait à chiffrer.

### Normes / compétences / upstream
ISO/IEC 27037/27041/27042, NIST SP 800-86 ; mandat et vie privée. Compétences : BUILD ingénieur tests Linux, OPERATE relecteur intégrité, ADVISE référent licences. Git, protection des preuves, tests et documentation. UP-013 Frida : rapport de non-régression de stabilité sur fixture propre, après recherche issues, sans technique de contournement ni données sensibles. Aucun envoi externe.

## Arbitrage capacité
6 JP bruts, 660 000 FCFA coût de développement ; 90 JP cumulés avant mutualisation (54+11+14+5+6), 108 JP avec réserve 20%, hors pilotage. Ne pas affecter automatiquement : priorité DFIR-002, coordination Compliance et validation juridique AML. Simulation des trois ventes : 5 200 000 FCFA HT, 3 380 000 coûts directs, 1 820 000 marge brute (35%).
