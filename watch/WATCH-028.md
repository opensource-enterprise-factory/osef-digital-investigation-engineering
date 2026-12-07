# WATCH-028 — Velociraptor v0.77.4 — contrôle de collecte et fiabilité des traces

Édition : 2026-12-07 | Publication : 2026-11-23 (rattrapage, pas une sortie du jour)

**Événement / échéance :** Publication de la version 0.77.4 annoncée le 23 novembre 2026 ; révision courte f48c1eb.

## Faits vérifiés auprès des sources primaires
Les mainteneurs annoncent de nouveaux artefacts Windows/macOS, des corrections de corrélation Sigma, des correctifs d'autorisations et de séparation entre organisations, et le retrait du support PGP pour certaines fonctions. La page du tag est marquée Latest lors de la consultation.

Sources : https://github.com/Velocidex/velociraptor/releases/tag/v0.77.4

https://docs.velociraptor.app/announcements/

## Limites
Pas d'exploitation, de collecte distante ou d'analyse de postes réels. Licence AGPLv3 du code principal, texte au tag consulté ; documentation CC BY-NC-SA 4.0, CLA à vérifier avant contribution ; dépendances et conditions des paquets à auditer. Ne pas reproduire la documentation dans une offre payante sans droits.

## Application proposée (non validée)
Endpoint Forensic Reliability & Evidence Export. Fixtures d'événements Windows et Linux fictifs et d'exports JSONL/ZIP contrôlés → analyse locale, hors ligne, d'un format d'export Velociraptor → normalisation UTC avec schéma partagé Zeek/Hayabusa → manifeste DFIR-002 → import Timesketch et rapport. Aucun agent ni serveur distant. Si l'outil exact ne supporte pas les fixtures, limiter le test au parseur/export et documenter l'écart.

- [Lab DFIR-005](../labs/DFIR-005.md) — issue #4
- [Meetup 005](../meetups/DFIR-MEETUP-005.md)
- [Offre BUS-006](../business/BUS-006.md)
- [Contribution UP-014](../upstream/UP-014.md)
- [Plan détaillé](../roadmap/2026-12-07-EXTENSIONS.md)

Normes : ISO/IEC 27037, 27042, 27043, NIST SP 800-86, RFC 3227 ; absence d'accréditation.

Compétences : Linux/Windows, formats JSONL, analyse de traces, normalisation UTC, tests et CI, gestion AGPL et revue sécurité.

Statut : proposé ; sources vérifiées, pas de Lab exécuté, pas de contact ni soumission.
