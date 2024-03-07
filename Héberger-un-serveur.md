# Héberger votre propre serveur
- Lancez votre jeu en multijoueur. Dans le menu d'accueil, ouvrez la console et tapez **customserver.gettoken** pour obtenir un token valable 3 mois. Il vous permet d'héberger une vingtaine de serveurs avec votre compte de jeu.
- Depuis l'interface de gestion de votre box internet, ouvrez le port 7210 en TCP/UDP.
- Lancez votre serveur en ouvrant le fichier `C:\Program Files (x86)\Steam\steamapps\common\Mount & Blade II Dedicated Server\bin\Win64_Shipping_Server\Alliance_Start.bat`

## Impossible de rejoindre votre serveur ?
- Vérifiez si votre parefeu autorise bien le port 7210.
- Dans le centre réseau et partage, ouvrez les propriétés de votre carte réseau et désactiver le **Protocole Internet version 6 (TCP/IPv6)**

## Free - Impossible d'ouvrir le port 7210 ?
- Ouvrez un autre port en TCP/UDP, par exemple 77000.
- Modifiez le fichier **Mount & Blade II Dedicated Server\bin\Win64_Shipping_Server\Alliance_Start.bat** et ajoutez **" /port 77000"** à la fin de la ligne.
- Modifiez le fichier **Mount & Blade II Dedicated Server\Modules\Native\ds_config_alliance.txt** et ajoutez **"set_port 77000"** à la liste des options.