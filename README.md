# CinemaSystem (V1 Beta)

**Logiciel de gestion de cinéma hors-ligne (Windows 10/11 64-bit) — Billetterie POS, programmation des séances, contrôle d'accès QR par serveur LAN mobile, affichage dynamique TV, recettes et sauvegardes SQLite.**

> **Statut : Bêta fermée (Proprietary / All Rights Reserved).**  
> Le code source n'est pas open-source. Pendant la période bêta, les utilisateurs autorisés disposent uniquement d'un droit limité d'installation et de test. Voir [`LICENSE`](./LICENSE).

## Fonctionnalités principales

- **Tableau de bord en temps réel :** indicateurs du jour (recettes DZD, billets vendus, occupation moyenne), séances du jour, dernières commandes filtrables, alertes et graphique des 7 derniers jours.
- **Mode Caisse (POS plein écran) :** vente rapide espèces / CIB (TPE), clavier numérique tactile, raccourcis clavier (`F1`, `F2`, `F3`), tickets 80 mm avec QR code réel et remboursements partiels ou totaux.
- **Programmation & Catalogue :** gestion des films, affiches locales compressées, salles (Normale & VIP), délais de nettoyage, assistant de planification et calendrier interactif.
- **Serveur LAN intégré (sans Internet) :**
  - **Application Mobile (`/pointage`) :** scan QR par caméra (`HTTPS`), contrôle d'entrée, historique et télécommande TV.
  - **Écrans TV du hall (`/tv`) :** affichage dynamique en `HTTP` des séances en cours et à venir.
- **Clôture de caisse & Traçabilité :** synthèse financière nette, écarts documentés, journal d'audit append-only.
- **Données & Backups :** sauvegarde/restauration atomique `SQLite` (`VACUUM INTO`), import/export **`CSV`, `JSON`, `HTML` et `XLSX`**, centre de notifications.
- **Zéro donnée personnelle client :** aucune donnée nominative spectateur n'est collectée.

## Stack technique

- **Desktop :** Tauri v2 (Rust) — installeur Windows `NSIS`
- **Interface :** React 19, TypeScript, Tailwind CSS v4, Lucide Icons
- **Base de données :** SQLite (`>= 3.45.0`) locale, hors-ligne

## Installation (Utilisateurs Bêta)

1. Téléchargez le dernier installeur Windows (`.exe`) depuis la page **Releases**.
2. Lancez l'installation (Windows 10/11 64-bit, mode utilisateur courant).
   > **Note Windows SmartScreen :** Lors de la première installation Windows, cliquez sur **Informations complémentaires → Exécuter quand même** (application Bêta non signée commercialement).
3. Consultez le guide intégré si vous activez le **Serveur LAN** (ports locaux `8787` / `8788` sur réseau privé).

## Équipe projet

- **MEGHERBI Mohammed Arslene**
- **MECHRI Warda**
- **MAAKER Meriem**
- **HALA Aida**
- **SEHNOUNE Fatima Zahra**

## Licence & Conditions Bêta

Ce logiciel est **propriétaire et distribué en version bêta**. L'auteur se réserve le droit de modifier, suspendre, retirer l'accès bêta ou exiger une licence commerciale à tout moment.  
Tous droits réservés — voir [`LICENSE`](./LICENSE).

## Sécurité & Support

Pour signaler un bug ou une vulnérabilité, consultez [`SECURITY.md`](./SECURITY.md) ou ouvrez un ticket via les [modèles d'issues](./.github/ISSUE_TEMPLATE/bug_report.md).
