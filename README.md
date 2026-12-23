# Site AGT Trading Communication

## Avant la mise en ligne
1. Ouvrez index.html avec un éditeur de texte.
2. Cherchez const WHATSAPP="" et mettez le numéro avec l'indicatif, sans espace ni + (ex. : 226XXXXXXXX).
3. Vérifiez les textes, surtout les services (ce sont des propositions).

## Mise en ligne sur GitHub Pages
1. Créez un nouveau dépôt public, par exemple agt.
2. Add file > Upload files : envoyez tous les fichiers décompressés (pas le zip).
3. Settings > Pages : branche main, puis Save.
4. Après quelques minutes, ouvrez l'adresse affichée par GitHub.

## Fichiers
index.html (le site), manifest.webmanifest, sw.js, icon-192.png, icon-512.png

## Activer l'espace de connexion
1. Sur console.firebase.google.com, créez un NOUVEAU projet et ajoutez une application Web (</>).
2. Dans espace.html, remplacez les valeurs de const FB par celles du projet.
3. Authentication : activez E-mail / Mot de passe. Paramètres > Domaines autorisés : ajoutez VOTRECOMPTE.github.io.
4. Créez la base Firestore. Dans Règles, collez firestore.rules en remplaçant admin@votre-domaine.com, puis publiez.
5. Créez le compte administrateur dans Authentication > Utilisateurs, avec ce même e-mail, puis connectez-vous sur le site.

## Rôles
- Administrateur : publications, comptes, nomination des gestionnaires.
- Gestionnaire : publications (publiques ou réservées) et activation des abonnés. Il crée d'abord un compte abonné, puis l'administrateur le nomme.
- Abonné : s'inscrit seul ; voit les contenus réservés tant que son abonnement est actif.

Le paiement n'est pas automatique : après réception, touchez +1 mois ou +12 mois.
