NEXUS MANAGER 5.0
=================
Prérequis : Windows 10/11 et Python 3.8+ (https://www.python.org, Tkinter inclus).
Lancement : double-clic sur Lancer_NEXUS.bat (ou : python nexus_manager.py).

OÙ SONT VOS DONNÉES ?
  accounts.json est écrit dans cet ordre de priorité :
  1. le dossier de la variable d'environnement NEXUS_DATA_DIR
  2. le dossier écrit sur la 1re ligne d'un fichier data_dir.txt placé à côté du script
     (exemple : D:\Mes comptes\NEXUS)
  3. le dossier du script, s'il est modifiable
  4. sinon %APPDATA%\NEXUS MANAGER
  Pour déplacer vos données : fermez l'appli, copiez accounts.json (et le dossier
  sauvegardes) dans le nouveau dossier, puis créez data_dir.txt avec ce chemin.

SAUVEGARDE AUTOMATIQUE (rien à faire)
  - Chaque création / modification / suppression est écrite tout de suite dans
    accounts.json ; si l'écriture échoue, elle est annulée et une erreur s'affiche.
  - Copie automatique dans le dossier "sauvegardes" : au démarrage, après les
    modifications, toutes les 2 minutes et à la fermeture (une copie max. toutes
    les 10 minutes, les 30 dernières sont gardées).
  - Une copie par jour (14 derniers jours) et vos sauvegardes manuelles (page Sécurité).
  - accounts.json.bak : état précédent, avant chaque écriture.
  - Si accounts.json est corrompu au démarrage, l'appli restaure depuis accounts.json.bak.
    S'il est supprimé pendant que l'appli tourne, il est recréé dans les 2 minutes.
    Dans les autres cas, recopiez une copie du dossier "sauvegardes" en accounts.json.
  - La barre du bas affiche l'heure de la dernière copie auto.

ATTENTION
  Les mots de passe sont chiffrés avec Windows DPAPI : ils ne se déchiffrent que
  dans la même session Windows. Les notes sont enregistrées en clair.
  Évitez d'installer l'appli dans "Program Files".
