FINANCE TRACKER 360 — Connexion Supabase

1. Ouvrez config.js avec le Bloc-notes.
2. Remplacez COLLER_ICI_VOTRE_CLE_PUBLISHABLE par la clé Publishable de Supabase (Project Settings > API Keys). Ne la collez pas ici dans le chat.
3. Ne mettez jamais la clé secret/service_role dans le navigateur.
4. Déposez index.html et config.js à la racine du dépôt GitHub.
5. Dans Cloudflare Pages, importez le dépôt : Framework preset = None, commande de build vide, dossier de sortie = /.
6. Ouvrez l'adresse pages.dev et connectez-vous avec l'utilisateur créé dans Supabase Authentication > Users.

Les données sont enregistrées dans ft360_user_data.app_data et synchronisées après les modifications. Les neuf tables métier précédemment créées restent disponibles pour une intégration structurée ultérieure ; cette version initiale utilise la table JSONB dédiée. Gardez RLS activé.
