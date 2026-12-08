# WATCH-030 — FQLite 5.41 : qualification des artefacts SQLite

Édition 2026-12-08 ; publication affichée 5 décembre 2026 (rattrapage), révision courte 329fc03. Source primaire : https://github.com/pawlaszczyk/fqlite/releases/tag/5.41. Dépôt https://github.com/pawlaszczyk/fqlite : Apache-2.0 annoncé, licence au tag inaccessible via la consultation effectuée ; dépendances à contrôler.

## Faits
La version annonce une meilleure reconnaissance de formats multimédias dans les champs binaires et de données compressées. Le dépôt décrit une bibliothèque/CLI headless et des exports de provenance CASE/UCO ; le serveur MCP est un prototype de recherche selon le projet. Ne pas attribuer toutes les capacités du README à cette version sans test.

## Application proposée
Comparer lecture SQLite standard et FQLite sur une base créée par OSEF contenant uniquement des mesures et images fictives, préserver DB et journaux, vérifier export et distinguer inconnu/observé. Exclure bases de navigateur, mots de passe, cookies, identifiants, déchiffrement et accès à des appareils tiers ; MCP non activé. [Lab 006](../labs/DFIR-006.md), [Meetup 001](../meetups/DFIR-MEETUP-001.md), [BUS-007](../business/BUS-007.md), [UP-016](../upstream/UP-016.md), [plan](../roadmap/2026-12-08-EXTENSIONS.md). Normes ISO/IEC 27037, 27042 ; CASE/UCO à qualifier. Compétences SQLite, Java, assurance qualité, provenance. Aucun résultat de récupération ni taux de succès promis.
