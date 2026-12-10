# WATCH-026 — BCEAO / SGCB — Audit des outils de supervision et modernisation du SI

Édition : 2026-12-07 | Publication : 2026-12-04

**Événement / échéance :** Dépôt des offres prévu le 29 janvier 2027 à 16 h 30 TU ; demandes d'information au plus tard le 19 janvier 2027.

## Faits vérifiés auprès des sources primaires
DAO/Z02/SGCB/11/2026, maître d'ouvrage SGCB de l'UMOA, un lot en deux phases conditionnelles : audit puis assistance à la modernisation après validation du diagnostic. Le DAO prévoit un maximum de cinq mois, principalement à Abidjan, un benchmark de quatre superviseurs (deux africains régionaux, deux internationaux), une équipe de cinq profils dont auditeur CISA ou équivalent et chef de mission avec au moins dix ans d'expérience. Audit du code source et de l'hébergement exclu. Validité des offres 120 jours. Prix forfaitaire HT non révisable. L'avis exige notamment un cabinet de renommée internationale avec références de supervision bancaire.

Sources : https://www.bceao.int/fr/appels-offres/recrutement-dun-cabinet-pour-la-realisation-dune-mission-daudit-des-outils

https://www.bceao.int/sites/default/files/2026-12/DAO-%20Mission%20daudit%20doutils%20informatiques%20de%20supervision%20du%20SGCB-UMOA%201.pdf

## Limites
Source primaire : avis HTML et texte du DAO consultés ; rendu image du PDF indisponible. Pas de vérification complète des pièces administratives, additifs ou admissibilité d'un groupement. OSEF/Africa SCALER : éligibilité non démontrée ; aucun contact, aucune offre déposée. Ne pas confondre démonstrateur DFIR et périmètre contractuel.

## Application proposée (non validée)
Auditabilité des données de supervision (démonstrateur générique). Deux institutions fictives émettent des rapports JSON/CSV → validateur Python → registre de provenance SHA-256 et matrice contrôles/risques → dossier de revue et comparaison d'architectures. SQLite local facultatif ; réutiliser DFIR-002/007, pas de connexion aux infrastructures du SGCB.

- [Lab DFIR-007](../labs/DFIR-007.md) — issue #9
- [Meetup 004](../meetups/DFIR-MEETUP-004.md)
- [Offre BUS-001](../business/BUS-001.md)
- [Contribution UP-004](../upstream/UP-004.md)
- [Plan détaillé](../roadmap/2026-12-07-EXTENSIONS.md)

Normes : DAO : ITIL, COBIT, ISO/IEC 27001 et principes de Bâle pertinents. Complément OSEF ISO/IEC 27037 (préservation) ; ne pas présenter un audit de conformité comme acquis.

Compétences : Audit SI, gouvernance data, architecture, sécurité et résilience, supervision bancaire, rédaction de marchés publics.

Statut : proposé ; sources vérifiées, pas de Lab exécuté, pas de contact ni soumission.


## Extension proposée — 2026-12-09
La page détaillée BCEAO affiche publication 6 décembre, la liste 4 décembre ; conserver les deux dates faute de confirmation. Date limite 29 janvier 2027 16h30 TU ; clarification 19 janvier. Éligibilité non démontrée. Sources : https://www.bceao.int/fr/appels-offres/recrutement-dun-cabinet-pour-la-realisation-dune-mission-daudit-des-outils et https://downloads.bceao.int/index.php/fr/appels-offres/appels-offres-marches-publics-achats?page=2 . Additifs non exhaustivement contrôlés.

## Vérification 2026-12-10
BCEAO : source https://downloads.bceao.int/index.php/fr/appels-offres/recrutement-dun-cabinet-pour-la-realisation-dune-mission-daudit-des-outils affiche 4 décembre, échéances inchangées. COBAC EDI 01/COBAC/DSI/2026 : PDF signé le 13 avril 2026 et échéance 15 mai 2026 à 23h59 Libreville (p.2, https://www.beac.int/wp-content/uploads/2026/04/COBAC-Avis-n%C2%B001.pdf), dépassée sauf relance non confirmée. AMI 02/COBAC/DSI/2026 SDSI : document daté du 30 décembre 2026 alors que la veille est au 10 décembre ; échéance imprimée 31 décembre (p.5, https://www.beac.int/wp-content/uploads/2026/04/AMI_SDI_COBAC2026.pdf). Ne pas traiter comme ouvert sans clarification officielle. Aucun contact.
