# HARDSOFT MANAGER — Production (Firebase)

Projet Firebase : `hardsoft-b43ae`. Connexion réelle (Firebase Authentication), données partagées (Cloud Firestore), droits appliqués côté serveur (`firestore.rules`).

## Mise en ligne

1. **Règles** : Firebase Console > Firestore Database > Règles : collez `firestore.rules`, puis Publier.
2. **Site** : depuis un ordinateur, `npm i -g firebase-tools`, `firebase login`, puis `firebase deploy` dans ce dossier (publie `public/` et les règles). Le site sera sur `https://hardsoft-b43ae.web.app`.
   Autre hébergeur : copiez `public/index.html`, puis ajoutez le domaine dans Authentication > Paramètres > Domaines autorisés.
3. **Premier administrateur** : ouvrez `https://hardsoft-b43ae.web.app/?setup`, saisissez le code d'installation (dans `firestore.rules`, ligne `setup ==`) et choisissez un mot de passe. Identifiant de connexion : `admin`. L'installation ne peut se faire qu'une fois.

## Fonctionnement

- Identifiant = identifiant libre (ou numéro de téléphone pour les clients), converti en `identifiant@hardsoft.app`.
- L'administrateur crée les comptes (Administration > Nouvel utilisateur) : le mot de passe provisoire est affiché une seule fois.
- Un client demande un accès depuis la page de connexion ; l'administrateur le valide et le rattache à une fiche client.
- Un client ne lit que ses documents, un technicien que ses demandes et interventions, selon les droits par module.
- Le journal d'audit est enregistré dans Firestore (lecture réservée à l'administrateur).

## Limites connues

- Aucun SMS ni paiement Mobile Money automatique : les messages sont à transmettre à la main.
- Mot de passe oublié : pas de réinitialisation automatique (pas d'e-mail réel). À traiter avec une Cloud Function.
- Les références (C5, F-405…) sont calculées par l'application : deux créations simultanées peuvent entrer en collision.
- Mentions légales des factures (IFU, RCCM, TVA) à ajouter.
- Activez App Check (Console > App Check) avant l'ouverture au public.
