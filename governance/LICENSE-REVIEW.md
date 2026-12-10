# Revue licences — 2026-12-02

| Composant | Licence constatée | Source |
|---|---|---|
| Timesketch | Apache-2.0 | https://github.com/google/timesketch/blob/master/LICENSE |
| OpenRelik serveur | Apache-2.0 | https://github.com/openrelik/openrelik-server |
| Autopsy | Apache-2.0 (code principal) | https://github.com/sleuthkit/autopsy |
| Plaso | Apache-2.0 | https://github.com/log2timeline/plaso |
| IRIS-web | LGPL-3.0 (dépôt principal) | https://github.com/dfir-iris/iris-web |

OSDFIR, GRR, Yeti, Hashr, dfTimewolf, Sleuth Kit, autres composants OpenRelik, sous-modules IRIS et dépendances : vérification restante. Aucun audit transitif ni validation juridique. Épingler versions et digests, générer SBOM, vérifier notices, redistribution et licences avant recette. IRIS v3 bêta non recommandé en production par son README ; choisir une version stable après revue.

## Complément 2026-12-04
- WATCH-014 : BSD selon README https://github.com/zeek/zeek ; vérifier texte du tag et sous-composants. Workshop Europe au CERN les 17–18 mars 2027, appel à présentations ouvert, date limite non confirmée.
- WATCH-015 : AGPL v3 pour le moteur ; DRL 1.1 pour les règles ; CLA autorisant certains usages propriétaires des contributions selon README. Vérifier texte des règles, tag et CLA avant redistribution ou contribution. Pas de contournement EDR.
- WATCH-016 : MIT pour le code principal, texte de main consulté ; tag, dépendances et binaires à contrôler.
- WATCH-017 : Communiqués institutionnels ; pas de licence logicielle applicable. Silver Notice déjà WATCH-009 ; pas de nouvelle fiche sur ce mécanisme.
- WATCH-018 : MVT License 1.1, adaptée de MPL 2.0 avec restriction d'usage. Ne pas la classer comme logiciel libre/open source au sens sans restriction d'usage. Vérifier licence au tag ; pas d'offre de surveillance ou d'investigation adversariale.
- MISP core AGPL v3 selon https://github.com/MISP/MISP ; modules et tags à vérifier séparément. Aucun audit transitif effectué.

## Complément 2026-12-05
ALEAPP v2026.5.0 : code MIT selon release et LICENSE main ; notices embarquées MIT/BSD-3-Clause et dépendances copyleft à inventorier, dont simplekml LGPL selon les mainteneurs. https://github.com/abrignoni/ALEAPP/releases ; https://github.com/abrignoni/ALEAPP/blob/main/LICENSE. Python 3.11 : PSF License Agreement et notices tierces https://docs.python.org/3.11/license.html. SQLite et autres dépendances : vérification au choix de la distribution. IRIS LGPL3 selon https://github.com/dfir-iris/iris-web ; version stable et licences transitives non validées. Rapports Europol/Canada : pas de licence logicielle applicable ; paraphrase et liens. Aucun audit binaire effectué.


## 2026-12-06
Prowler OSS Apache-2.0 déclaré : https://github.com/prowler-cloud/prowler?s=09 ; la version 5.54.0 et sa révision dc8ad4a sont confirmées par https://github.com/prowler-cloud/prowler/releases/tag/5.54.0. Licence tag, transitives, benchmarks CIS, produit SaaS et droits de redistribution à vérifier séparément. Frida-core wxWindows Library Licence 3.1 : https://github.com/frida/frida-core/blob/main/COPYING ; ne pas généraliser à tous composants/artefacts ; 17.31.0 candidat seulement. SQLite proposé, vérifier statut et éventuelles extensions à l'implémentation. Aucun SBOM exécuté ni validation juridique.


## 2026-12-07
Velociraptor v0.77.4 : code principal AGPLv3, texte au tag https://github.com/Velocidex/velociraptor/blob/v0.77.4/LICENSE ; obligations de mise à disposition du source correspondant en cas de modification et usage réseau selon section 13 ; vérifier portée, dépendances et redistribution. Documentation https://github.com/Velocidex/velociraptor-docs/blob/master/LICENSE sous CC BY-NC-SA 4.0 : ne pas reprendre dans des cours commerciaux sans droit approprié. CLA externe https://github.com/Velocidex/velociraptor/blob/master/CLA.md à examiner avant contribution. IEEE et BCEAO : documents publics, pas de licence logicielle applicable ; paraphrases/liens, pas de copie de publications. Python 3.11+ candidat déjà examiné ; version corrective, SBOM et licences transitives à valider avant réalisation.


## Extension proposée — 2026-12-08
MobSF 4.7.1 GPL-3.0-only déclaré par https://pypi.org/project/mobsf/4.7.1/, licence du tag non accessible lors de la lecture ; FQLite Apache-2.0 déclaré par https://github.com/pawlaszczyk/fqlite, texte du tag 5.41 non accessible ; c2pa-rs MIT OU Apache-2.0 déclaré par https://github.com/contentauth/c2pa-rs, version compatible à sélectionner. C2PA 2.5 : spécification, pas licence logicielle. Vérifier obligations GPL en cas de distribution, notices, droits de documentation, SBOM, versions, digests, CLA/DCO et licences transitives. Pas d'audit binaire ni juridique.
[Plan détaillé](../roadmap/2026-12-08-EXTENSIONS.md). Aucun test exécuté, aucun engagement.


## Extension proposée — 2026-12-09
Crush v0.27.0 Apache-2.0 et IRMind v0.7.5 MIT OU Apache-2.0 déclarés sur dépôts principaux ; lectures au tag exact non abouties. Exchange SE propriétaire, aucune redistribution/installation au Lab. Versions, digests, notices, SBOM et licences transitives à vérifier avant réalisation. Sources WATCH-031–033.

## EXT-DFIR-20261210
UAC : Apache-2.0 indiqué sur script principal main, https://github.com/tclahr/uac/blob/main/uac ; licences tierces https://github.com/tclahr/uac/blob/main/LICENSES.md. Tag v3.5.0 non vérifié ; SBOM et audit avant utilisation/redistribution. EDRM 2.0 référentiel méthodologique, pas une licence logicielle.
