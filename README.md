# TchadTransfert — Plateforme Nationale de Transfert d'Argent (République du Tchad)

Application web complète prête à être déployée (**React 19 + TypeScript + Tailwind CSS v4 + Node.js / Express + Firebase Firestore**).

## Contenu principal

- **Authentification & récupération de compte confirmée** : création de compte avec confirmation OTP à 6 chiffres (SMS/E-mail), code PIN et clé de récupération unique (`RC-XXXX-XXXX-XXXX`), plus récupération d'un ancien compte par **code OTP + PIN** ou **clé personnelle + question secrète**.
- **Transferts nationaux (FCFA / XAF)** : grille tarifaire transparente, référence unique, code de retrait haché à usage unique, reçu imprimable, export CSV et protection atomique contre le double paiement.
- **Clients & KYC** : création de dossiers clients, contrôle des pièces d'identité (CNI, passeport, permis, carte consulaire, attestation) et suivi du niveau de risque.
- **Agences & 23 provinces** : réseau pilote (N'Djaména, Moundou, Abéché) et déploiement national progressif.
- **Caisse & trésorerie** : ouverture/clôture de caisse, rapprochement d'espèces, gestion des écarts, approvisionnements et mouvements immuables.
- **Comptabilité & piste d'audit** : grand livre en partie double, commissions agences, journal d'audit append-only.
- **Notifications, incidents & administration** : réclamations, alertes fraude/liquidité, gestion des rôles (RBAC), paramètres nationaux et spécification OpenAPI (`/api/v1/openapi.json`).

## Installation locale

1. **Prérequis** : Node.js 20+ (recommandé : Node 22).
2. **Installer les dépendances** :
   ```bash
   npm install
   ```
3. **Variables d'environnement** :
   Copiez `.env.example` vers `.env` et renseignez si nécessaire `RECOVERY_SIGNING_SECRET` (une clé forte aléatoire pour signer les défis OTP en production).
4. **Lancer en développement** :
   ```bash
   npm run dev
   ```
   L'application et l'API Express `/api/v1/*` démarrent sur `http://localhost:3000`.

## Build & déploiement en production

```bash
npm run build
npm start
```

- `npm run build` compile le frontend React (`dist/`) et le serveur Express (`server.js`).
- `npm start` exécute le serveur de production (`node server.js`).
- Déployez également `firestore.rules` sur votre projet Firebase avant la mise en ligne.
- Note : pour activer l'envoi réel de SMS/e-mails OTP au Tchad, connectez votre passerelle agréée dans la route `POST /api/v1/auth/otp/request` de `server.ts`.
