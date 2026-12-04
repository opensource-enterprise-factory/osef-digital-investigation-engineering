# WATCH-014 — Zeek — correctifs de sécurité 9.0.2 / 8.0.12

Édition 2026-12-04. Date de publication / événement : 2026-12-02 ; rappel officiel 2026-12-03.

## Faits confirmés dans les sources primaires
Les mainteneurs annoncent deux versions correctives LTS. La 9.0.2 corrige six problèmes de sécurité dont deux critiques, une régression de smb_mapping.log et ajoute une métrique de perte de journaux. L'équipe recommande une mise à jour rapide.

- https://community.zeek.org/t/zeek-bugfix-security-releases-8-0-12-and-9-0-2/8112
- https://github.com/zeek/zeek/releases/tag/v9.0.2
- https://zeek.org/get-zeek/
- https://community.zeek.org/t/zeek-newsletter-issue-69-november-2026/8114

## Licence / échéance / version
BSD selon README https://github.com/zeek/zeek ; vérifier texte du tag et sous-composants. Workshop Europe au CERN les 17–18 mars 2027, appel à présentations ouvert, date limite non confirmée.

## Analyse et proposition OSEF
Priorité P0 pour les exploitants qui utilisent Zeek : inventaire autorisé et validation de mise à jour en préproduction ; aucun parc OSEF ou client déclaré vulnérable. Les métadonnées réseau sont aussi des preuves à protéger.

[Lab DFIR-005](../labs/DFIR-005.md) · [Meetup 005](../meetups/DFIR-MEETUP-005.md) · [Offre BUS-006](../business/BUS-006.md) · [Piste UP-007](../upstream/UP-007.md) · [Plan technique et commercial](../roadmap/2026-12-04-EXTENSIONS.md).

Aucun test, contrat, contact ni déploiement réalisé. Éligibilité et droit local à vérifier. Sources consultées le 4 décembre 2026.
