# WATCH-029 — MobSF v4.7.1 : sécurité des outils d'analyse mobile

Édition 2026-12-08 ; publication 2026-12-07 (PyPI et release), rattrapage depuis la dernière veille. Priorité P0 pour les utilisateurs concernés, P1 pour le Lab. Révision courte ef96410, signature GitHub affichée vérifiée (pas de vérification cryptographique locale).

## Faits
Les notes de version annoncent des corrections de sécurité concernant l'authentification de l'API, les limites d'extraction et la validation des analyses dynamiques, ainsi que la mise à jour de LIEF et de dépendances. Le paquet 4.7.1 déclare GPL-3.0-only et Python >=3.12,<4. Les licences des composants, images et du tag exact n'ont pas toutes été lues. Sources : https://github.com/MobSF/Mobile-Security-Framework-MobSF/releases/tag/v4.7.1 ; https://pypi.org/project/mobsf/4.7.1/ ; https://github.com/MobSF/Mobile-Security-Framework-MobSF .

## Application proposée
Qualifier un outil d'analyse d'applications, pas un outil universel d'acquisition de téléphone. App OSEF fictive, analyse statique locale, intégrité des rapports et contrôles d'accès. Aucun appareil, compte ou application tiers ; aucun test d'exploitation ni transfert externe. Voir [Lab 002](../labs/DFIR-002.md), [Meetup 001](../meetups/DFIR-MEETUP-001.md), [BUS-007](../business/BUS-007.md), [UP-015](../upstream/UP-015.md), [plan](../roadmap/2026-12-08-EXTENSIONS.md). Normes candidates ISO/IEC 27037, 27041, NIST SP 800-86, OWASP MASVS (https://mas.owasp.org/MASVS/). Compétences AppSec mobile, CI, protection des rapports, licences. Aucun déploiement ni date de support garantie.
