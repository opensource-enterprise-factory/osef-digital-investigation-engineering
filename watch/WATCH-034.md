# WATCH-034 — UAC v3.5.0 : fiabilité du transfert de preuves Unix

Édition 2026-12-10. Publication primaire et changelog 2026-12-07 ; rattrapage, relayé le 9 décembre. Version v3.5.0, révision courte 04c24b9, commit affiché vérifié par GitHub. Source : https://github.com/tclahr/uac/releases/tag/v3.5.0.

**Faits :** reprise des transferts après erreurs sur stockages objet et SFTP, évolution de la collecte de journaux de services et des références ATT&CK. Les notes de version ne prouvent pas l'exhaustivité ni la fiabilité sur une installation particulière.

**Licence :** Apache-2.0 indiquée dans le script principal de la branche main (https://github.com/tclahr/uac/blob/main/uac), liste de composants tiers https://github.com/tclahr/uac/blob/main/LICENSES.md. Lecture de LICENSE au tag exact échouée ; pas d'audit transitif. Épingler le SHA complet et vérifier tous les composants avant exécution/redistribution.

**Proposition :** vérifier la fiabilité du transfert d'archives fictives sur un simulateur local, sans collecte sur hôtes réels, sans service externe, sans identifiants. Pertinence potentielle pour les SOC, CERT et opérateurs cloud UEMOA/CEMAC confrontés à des liaisons intermittentes, sans présumer de leur situation.

Rattachements : [DFIR-005](../labs/DFIR-005.md) (#4), [Meetup 005](../meetups/DFIR-MEETUP-005.md), [BUS-006](../business/BUS-006.md), [UP-020](../upstream/UP-020.md), [plan détaillé](../roadmap/2026-12-10-EXTENSIONS.md). Statut : proposé, aucun test exécuté.
