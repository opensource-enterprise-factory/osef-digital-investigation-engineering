# Règles OSEF — Digital Investigation

## Conformité et éthique
- N'enquêter que dans un mandat explicite, selon la loi et les autorisations applicables.
- Utiliser **uniquement des données fictives ou juridiquement autorisées** dans les Labs. Interdit : intrusion, surveillance illicite, exposition d'identifiants, collecte de données personnelles non nécessaires.
- Préserver les originaux, sceller les copies, hacher SHA-256, horodater en UTC, journaliser l'auteur, l'accès, la transformation et la restitution. Un hash seul ne démontre ni autorisation ni chaîne de garde.
- Interprétation humaine obligatoire ; une alerte ou corrélation n'est pas une preuve de culpabilité.
- Normes à étudier et vérifier selon la version applicable : ISO/IEC 27037, 27041, 27042, 27043, 27050 ; NIST SP 800-86 ; RFC 3227 ; recommandations INTERPOL.
- Évaluer souveraineté, localisation, rétention, droits d'accès, consentement et transferts transfrontaliers selon le pays.

## Workflow
1. Vérifier les sources primaires, date de publication **et** date des faits.
2. Rechercher les doublons dans GitHub, citer les fiches existantes et enrichir au besoin.
3. Issue pour le suivi et branche dédiée pour les fichiers. Chaque modification par pull request, au moins une revue compétente, tests de liens/Markdown et checklist de sécurité.
4. Versions et licences des dépendances à vérifier *avant* implémentation ; inventorier le SBOM et les images.
5. Aucun SSH manuel pour déployer un environnement d'exploitation ; automatiser via code revu et CI/CD.
6. Critères de validation explicites, résultats attachés sans divulgation de preuves sensibles.
7. Séparer fait sourcé, analyse et opportunité proposée ; jamais d'organisation présentée comme cliente ou partenaire sans confirmation.

## Format WATCH
Identifiant ; date de rédaction ; date du fait ; date de publication ; catégorie ; sources ; résumé prouvé ; degré de confiance ; limites ; intérêt Afrique ; Labs/Meetups/business/upstream ; actions ; responsable ; échéance ; statut.

## Format Lab
Périmètre autorisé ; hypothèses ; architecture ; alternatives ; pourquoi ces composants ; ressources estimées ; prérequis ; étapes détaillées ; tests reproductibles ; critères de validation ; nettoyage ; risques ; coûts à confirmer ; apport upstream.
