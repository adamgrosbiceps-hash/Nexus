NEXUS — PWA ANDROID / GITHUB PAGES
==================================

Le projet est prêt pour GitHub Pages et l'installation comme application Android.

CONTENU
-------
- index.html : site Nexus (thème sombre et fonctions existantes conservés)
- manifest.webmanifest : identité de l'application installable
- sw.js : cache de l'application pour une ouverture hors connexion après première visite
- assets/ : icônes Android et Apple, dont le logo N personnalisé
- .nojekyll : désactive le traitement Jekyll de GitHub Pages

PUBLIER SUR GITHUB PAGES
------------------------
1. Connecte-toi sur https://github.com et crée un nouveau dépôt, par exemple "nexus".
2. Décompresse ce dossier sur ton ordinateur.
3. Envoie TOUS les fichiers et dossiers de ce projet à la racine du dépôt GitHub
   (index.html doit être à la racine, pas dans un sous-dossier).
   Tu peux le faire avec GitHub Desktop ou avec VS Code + l'extension Git.
4. Sur GitHub, ouvre Settings > Pages.
5. Dans "Build and deployment", choisis "Deploy from a branch".
6. Choisis la branche "main" et le dossier "/ (root)", puis Save.
7. Attends la publication. GitHub affichera une adresse du type :
   https://TON-PSEUDO.github.io/nexus/

INSTALLER SUR ANDROID
---------------------
1. Sur ton téléphone Android, ouvre l'adresse GitHub Pages dans Google Chrome.
2. Attends que la page ait fini de charger.
3. Ouvre le menu ⋮ de Chrome.
4. Choisis "Installer l'application" ou "Ajouter à l'écran d'accueil"
   (le libellé dépend de la version de Chrome).
5. Confirme : Nexus apparaîtra avec son icône N personnalisée.
6. Lance Nexus depuis son icône : l'application s'ouvre en mode autonome,
   sans barre d'adresse classique.

MISE A JOUR
-----------
Après une modification du site, renvoie les fichiers modifiés sur GitHub.
Si le téléphone garde l'ancienne version, ferme Nexus puis recharge la page.
Le cache de l'application est versionné dans sw.js : pour forcer une mise à jour
du cache lors d'un changement important, remplace "nexus-shell-v1" par "nexus-shell-v2".

A SAVOIR
--------
- GitHub Pages fournit le HTTPS nécessaire à l'installation PWA.
- Le cache permet de rouvrir l'interface après une première visite en ligne.
- Les données enregistrées en localStorage restent propres à chaque navigateur/appareil :
  elles ne se synchronisent pas automatiquement entre ordinateur et téléphone.
- Certaines ressources externes (comme les polices Google) peuvent nécessiter Internet.
- Le dossier ne publie rien tout seul : il faut effectuer les étapes GitHub Pages ci-dessus.
