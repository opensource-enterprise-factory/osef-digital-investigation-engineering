# Plan des extensions — 2026-12-03

Réutilisation des Labs, Meetups, offres et pistes upstream existants, sans nouvelle issue ni modification des charges approuvées. Aucun script exécuté. Données exclusivement synthétiques et environnements isolés autorisés.

## DFIR-007 — échange de dossier fictif (WATCH-009/013, issue #9)
Architecture : deux tenants locaux simulés, stockage privé et registre JSONL, échange de métadonnées JSON minimisées, revue à deux personnes et manifeste SHA-256. Python standard library ; PostgreSQL optionnel. Justification : séparer données, métadonnées, rôles et approbation sans accès à INTERPOL ni transfert réel.
Prérequis : DFIR-001/003/004/008 validés, mandat fictif, 2 vCPU/4 Go/20 Go supplémentaires (hypothèse). +4 JP : schéma et 10 dossiers synthétiques (1), règles d'accès et revue (1), Makefile et Compose local versionné si utile, versions épinglées sans port public (1), tests et rapport (1). CI : refus inter-tenant, approbation obligatoire, détection modification, rétention fictive. Recette : 10/10 dossiers classés correctement, zéro accès interdit dans les tests, trace complète. Coût lab 4 × 100 000 + 20 000 = 420 000 FCFA.
Normes : ISO/IEC 27037/27043, recommandations GAFI 24/25/40 à examiner selon mandat. Compétences : IAM, protection données, gouvernance, preuve, tests et revue juridique.

## DFIR-003 — KYB/factures/paiements synthétiques (WATCH-010/011, issue #7)
Architecture : générateur déterministe Python → CSV/JSONL factices → validation schéma → rapprochement SQL local → dossier de revue humaine. PostgreSQL optionnel ; SQLite pour scénario minimal. Justification : explicabilité, minimisation et répétabilité. Prérequis DFIR-002/005, 2 vCPU/4 Go/20 Go indicatifs, 100 transactions fictives dont 10 anomalies connues.
+4 JP : modèle et vérité terrain (1), générateur et rapprochement (1), Makefile/CI versions épinglées (1), mesures et rapport (1). Recette : retrouver les 10 anomalies injectées, mesurer précision/rappel et faux positifs, vérifier empreintes, refuser entrées invalides. Aucun jugement automatique de culpabilité. Coût 420 000 FCFA.
Normes : ISO/IEC 27037 et GAFI 10/24/25 selon textes applicables. Compétences : SQL, qualité des données, audit, finance.

## DFIR-002 — benchmark de chaîne de garde (WATCH-012, issue #2)
Architecture : générateur Python, source lecture seule, copie de travail, manifestes SHA-256, registre transferts, vérificateur indépendant. Justification : simplicité, coût faible, répétabilité. Prérequis issue #2 terminée, revue indépendante, jeu fictif, 2 vCPU/4 Go/20 Go existants.
+3 JP : protocole et fixtures (1), répétitions Makefile/CI avec versions enregistrées (1), revue et brouillon atelier (1). Recette : trois répétitions mêmes résultats, 100 % altérations injectées détectées, limites documentées. Coût 310 000 FCFA (3 × 100 000 + 10 000). NIST SP 800-86 https://csrc.nist.gov/pubs/sp/800/86/final ; ISO/IEC 27037 ; RFC 3227. Compétences : rédaction scientifique, anglais technique, tests, expérimentation. Aucune certification ni soumission confirmée.

## Licences et versions
Python PSF et licences historiques https://www.python.org/psf/summary/ ; PostgreSQL License https://www.postgresql.org/about/press/presskit18/base/. Python 3.12, PostgreSQL 18 proposés (majeures, pas dernière version alléguée) ; patch, digest, SQLite, dépendances et licence code OSEF à vérifier avant implémentation. SBOM, notices, versions et images épinglées avant recette. Les anciennes licences du fichier restauré restent à revérifier au tag.

## Meetups existants
- 004 : 25 min coopération/mandat, 20 min démo tenants fictifs et revue, 15 min benchmark et DFRWS, 10 min questions. Public : CERT, CENTIF/ANIF, DPO, universités. Intervenants potentiels par fonction : juriste, responsable renseignement financier autorisé, chercheur DFIR. Coordonner meetup KYC #136.
- 002 : 20 min KYB et pièces, 25 min rapprochement fictif, 15 min précision/rappel et revue. Public : banques, PSP, audit, conformité. Profils : responsable LBC/FT, auditeur, data engineer. Aucun invité confirmé ni contacté.

## Offres COSS — hypothèses FCFA HT, non cotations
| Offre existante / spécialisation | Prix | Coût direct | Marge brute | SLA proposé |
|---|---:|---:|---:|---|
| BUS-005 pilote dossier interinstitutionnel | 4 000 000 | 2 600 000 | 35% | accusé réception J+1 ouvré |
| BUS-003 rapprochement KYB/fraude | 3 000 000 | 1 950 000 | 35% | accusé réception J+1 ouvré, recette SOW |
| BUS-007 atelier reproductibilité | 1 200 000 | 780 000 | 35% | support pédagogique 5 jours ouvrés |
| BUS-001 diagnostic traçabilité LBC/FT | 1 500 000 | 975 000 | 35% | rapport SOW, accusé réception J+1 ouvré |

Coûts respectifs : 22 JP × 100 000 + 400 000 ; 17 JP × 100 000 + 250 000 ; 6 JP × 100 000 + 180 000 ; 8 JP × 100 000 + 175 000. Hors frais généraux, fiscalité, déplacements et assurance à recalculer. Marge = (prix-coût direct)/prix. SLA non contractuels, sans astreinte ni délai de résolution garanti.
Prospects par fonction, non qualifiés : BUS-005 responsables CERT/CSIRT et SI justice/autorités compétentes ; BUS-003 directeurs conformité/fraude/DSI banques et PSP ; BUS-007 responsables formation/laboratoires universitaires ; BUS-001 responsables audit et LBC/FT. UEMOA/CEMAC. Aucun contact ni besoin individuel établi.

## Upstream et actions
UP-004 DFIR-IRIS : exemple de dossier fictif et export minimisé après vérification du backlog https://github.com/dfir-iris/iris-web ; UP-005 Autopsy/Sleuth Kit : fixture synthétique et protocole de validation https://github.com/sleuthkit/autopsy . Vérifier licences et tags, discussions et tests avant PR ; aucune contribution envoyée.
Avant le 8 décembre : ADVISE/chef de projet décident atelier DFRWS Europe (18/12) ; avant le 15 décembre : plan article Amériques (11/01/2027 AoE), uniquement si résultats validés. BUILD et OPERATE terminent issue #2 avant benchmark. Extensions +11 JP non approuvés ; total proposé 65 JP hors réserve et pilotage (54 existants). Aucun nouveau Lab autonome ni serveur manuel.
