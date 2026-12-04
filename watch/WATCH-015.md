# WATCH-015 — Hayabusa 4.5.1 — intégrité VHDX et détection audit Windows

Édition 2026-12-04. Date de publication / événement : 2026-12-02 (rattrapage non traité le 03/12).

## Faits confirmés dans les sources primaires
La version 4.5.1 corrige notamment les détections de modification de politique d'audit (événement 4719), et adapte le test de non-écrasement de l'image VHDX aux catégories configurées. Le projet vérifie désormais les signatures CLA sur les PR.

- https://github.com/Yamato-Security/hayabusa/releases
- https://github.com/Yamato-Security/hayabusa
- https://github.com/Yamato-Security/hayabusa/blob/main/LICENSE.txt

## Licence / échéance / version
AGPL v3 pour le moteur ; DRL 1.1 pour les règles ; CLA autorisant certains usages propriétaires des contributions selon README. Vérifier texte des règles, tag et CLA avant redistribution ou contribution. Pas de contournement EDR.

## Analyse et proposition OSEF
Les SOC et banques peuvent améliorer la fiabilité de chronologies Windows et la protection des originaux. Détection != preuve de compromission.

[Lab DFIR-005](../labs/DFIR-005.md) · [Meetup 005](../meetups/DFIR-MEETUP-005.md) · [Offre BUS-006](../business/BUS-006.md) · [Piste UP-008](../upstream/UP-008.md) · [Plan technique et commercial](../roadmap/2026-12-04-EXTENSIONS.md).

Aucun test, contrat, contact ni déploiement réalisé. Éligibilité et droit local à vérifier. Sources consultées le 4 décembre 2026.
