Jamespot Wrapped - Récapitulatif Annuel 📊
Une application web interactive générant un récapitulatif annuel personnalisé pour les utilisateurs de Jamespot (similaire à "Spotify Wrapped"). Elle inclut un tableau de bord pour l'utilisateur et un panneau d'administration pour gérer les messages globaux.

✨ Fonctionnalités
Côté Utilisateur (User Digest)
Statistiques Clés : Affichage du nombre total d'actions et du temps passé.

Top Fonctionnalités : Classement des 3 fonctionnalités les plus utilisées avec icônes et descriptions.

Design Réactif : Interface moderne et animée utilisant Tailwind CSS.

Message de l'équipe : Affichage dynamique d'un message configuré par les administrateurs.

Partage : Bouton pour simuler le partage du récapitulatif.

Côté Administrateur (Admin Panel)
Édition en temps réel : Modification du message de vœux affiché sur tous les récapitulatifs utilisateurs.

Persistance des données : Sauvegarde automatique sur Firebase Firestore.

Historique : Suivi de l'ID de l'admin ayant fait la dernière modification.

🛠️ Stack Technique
Frontend : HTML5, JavaScript (ES Modules), Tailwind CSS (via CDN).

Backend / BaaS : Firebase v11.6.1 (Firestore & Authentication).

Architecture : Single File Component (toute la logique est dans un seul fichier HTML pour la portabilité).

🚀 Installation et Configuration
Puisque l'application s'attend à ce que des variables globales (__firebase_config, __app_id) soient injectées (probablement par un environnement serveur), voici comment la faire tourner localement :

1. Prérequis
Un compte Google pour créer un projet Firebase Console.

Un navigateur web moderne.

2. Configuration Firebase
Créez un projet sur la console Firebase.

Activez Firestore Database (mode test pour commencer).

Activez Authentication et activez le fournisseur Anonyme (Anonymous).

Récupérez votre objet de configuration (dans les paramètres du projet > Général > Vos applications > Web).

3. Modification du code pour le local
Ouvrez le fichier HTML et modifiez le début du script pour y coller vos vrais identifiants à la place des vérifications typeof :

JavaScript

// Remplacez les lignes 13-15 par ceci pour tester en local :

const appId = 'mon-app-id'; // Votre ID unique

const firebaseConfig = {
  apiKey: "VOTRE_API_KEY",
  authDomain: "VOTRE_PROJET.firebaseapp.com",
  projectId: "VOTRE_PROJET_ID",
  storageBucket: "VOTRE_PROJET.appspot.com",
  messagingSenderId: "...",
  appId: "..."
};

const initialAuthToken = null;
4. Structure de la Base de Données (Firestore)
L'application écrit et lit dans le chemin suivant : artifacts/{appId}/public/data/jamespot_digest_config/admin_message

Document attendu :

message (string) : Le message de l'admin.

lastUpdatedBy (string) : UID de l'admin.

timestamp (string) : Date de modification.

🔒 Règles de Sécurité Firestore
Pour sécuriser l'application en production, ajoutez ces règles dans l'onglet "Rules" de Firestore :

Plaintext

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /artifacts/{appId}/public/data/jamespot_digest_config/admin_message {
      allow read: if true; // Tout le monde peut lire le message
      allow write: if request.auth != null; // Seuls les utilisateurs connectés peuvent écrire
    }
  }
}
🖥️ Utilisation
Ouvrez le fichier index.html dans votre navigateur.

L'application chargera les données "Mock" de l'utilisateur (Alice Dupont).

Cliquez sur le bouton "Mode Admin (Configuration)" en haut à droite pour basculer vers l'interface d'édition.

Modifiez le message et sauvegardez. Le changement est instantané pour tous les utilisateurs.

📝 Auteur
Projet développé pour Jamespot.
