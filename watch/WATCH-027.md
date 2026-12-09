# WATCH-027 — IEEE WIFS 2026 — recherche en forensic multimédia et sécurité

Édition : 2026-12-07 | Publication : Date de publication de l'annonce non indiquée

**Événement / échéance :** 7–11 décembre 2026, Sendai (Japon) ; échéance articles 15 juillet 2026, passée.

## Faits vérifiés auprès des sources primaires
Le programme annoncé couvre notamment forensic multimédia, biométrie, apprentissage adversarial, cryptographie, analyse forensique et vie privée. La conférence est annoncée du 7 au 11 décembre.

Sources : https://signalprocessingsociety.org/events/2026-ieee-international-workshop-information-forensics-and-security-wifs

https://wifs2026.utt.fr/

## Limites
Aucun résultat scientifique, présentation effectivement tenue, accès distant ni publication d'actes confirmé. Pas de nouvel appel à articles ouvert. Ne pas reproduire les articles sans contrôler les droits.

## Application proposée (non validée)
Benchmark frugal de provenance d'images synthétiques. Générateur local de fichiers PGM synthétiques → copie source en lecture seule → transformation contrôlée sur copie → manifeste SHA-256 → oracle de vérité terrain → rapport de limites. Réutiliser le benchmark DFRWS de DFIR-002.

- [Lab DFIR-002](../labs/DFIR-002.md) — issue #2
- [Meetup 001](../meetups/DFIR-MEETUP-001.md)
- [Offre BUS-007](../business/BUS-007.md)
- [Contribution UP-002](../upstream/UP-002.md)
- [Plan détaillé](../roadmap/2026-12-07-EXTENSIONS.md)

Normes : ISO/IEC 27037, 27042 ; RFC 3227 ; pas de norme biométrique ni évaluation d'authenticité revendiquée.

Compétences : Python, expérimentation reproductible, analyse de signal, provenance numérique, interprétation des résultats, rédaction scientifique.

Statut : proposé ; sources vérifiées, pas de Lab exécuté, pas de contact ni soumission.

## Enrichissement 2026-12-08 — programme détaillé WIFS
Source organisateur : https://wifs2026.utt.fr/technical-program ; date de publication du programme non établie ; sessions annoncées pour le 8 décembre, pas de confirmation des présentations ni des résultats. Trois axes : corrélation d'indicateurs préservant la confidentialité, détection collaborative AML de cycles d'entités, provenance C2PA partielle ; également sujets IoT/mTLS et analyse audio IA. Aucun nouveau CFP. Le site C2PA affiche la spécification 2.5 (https://spec.c2pa.org/) ; le SDK Rust c2pa-rs déclare MIT ou Apache-2.0 (https://github.com/contentauth/c2pa-rs), version compatible à sélectionner. Ne pas confondre signature, provenance et véracité d'une scène. Ne pas reproduire ni prétendre implémenter les articles sans lecture ni vérification des droits. Deux exercices originaux : enrichir DFIR-002 par états de provenance, DFIR-003 par mesure de divulgation minimale et faux rapprochements sur jeux locaux. [Plan](../roadmap/2026-12-08-EXTENSIONS.md), [Lab 003](../labs/DFIR-003.md), [Meetup 002](../meetups/DFIR-MEETUP-002.md), [BUS-003](../business/BUS-003.md), [UP-017](../upstream/UP-017.md). L'absence de preuve de confidentialité cryptographique interdit de présenter ce POC comme un protocole sécurisé de mutualisation.


## Extension proposée — 2026-12-09
Programme mis à jour le 3 décembre : session du 9 décembre sur attribution d'images synthétiques et détection d'images satellite manipulées. Aucun résultat confirmé ; réutiliser benchmark multimédia DFIR-002, aucune charge nouvelle. https://wifs2026.utt.fr/technical-program .
