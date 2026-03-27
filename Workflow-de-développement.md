# Prérequis
- [Créer un compte GitHub](https://github.com/)
- Installer "Mount & Blade II Dedicated Server" depuis votre bibliothèque Steam (affichez les outils si vous ne le voyez pas)
___

# Mettre en place l'environnement de travail

## 1) Récupérer le code sur le répertoire public "Alliance"
- Clonez la branche par défaut de [Alliance](https://github.com/Byak0/Alliance) depuis Visual Studio
- Ajoutez les variables d'environnement BANNERLORD_GAME_DIR et BANNERLORD_SERVER_DIR 
<img width="641" height="64" alt="image" src="https://github.com/user-attachments/assets/a14b1e19-a1f7-40f9-89b1-324c8948cacd" />

- Faites un build de la solution
## 2) C'est prêt !
- Dans Visual Studio, lancez le jeu en démarrant le projet "Alliance.Client"
<img width="231" height="34" alt="image" src="https://github.com/user-attachments/assets/9e481bf4-227e-4573-a468-3e12a9537add" />


- Dans une autre instance de Visual Studio, lancez le serveur en démarrant le projet "Alliance.Server" (plus d'infos dans **[Héberger votre propre serveur](https://github.com/Byak0/Alliance/wiki/H%C3%A9berger-un-serveur)**)
<img width="259" height="34" alt="image" src="https://github.com/user-attachments/assets/7f348eeb-5125-4b29-a1f3-6a635d21b851" />


___

# Contribuer au code
## 1) Faites vos modifications
- Créez votre propre branche de travail basée sur la branche par défaut (en principe il s'agit de la dernière version ciblée).
- Faites vos modifications.
- Faites un build de la solution. Vos modules Client et Serveur seront automatiquement mis à jour.
- Dans Visual Studio, lancez les projets "Alliance.Client" et "Alliance.Server" pour tester vos modifications.
- Commitez et poussez vos changements.
## 2) Fusionner vos modifications avec la branche dev
- Allez sur le répo [Alliance](https://github.com/Byak0/Alliance).
- Cliquez sur "[Pull requests](https://github.com/Byak0/Alliance/pulls)" > "[New pull request](https://github.com/Byak0/Alliance/compare)".
- Sélectionnez "base: dev" et "compare: [votre branche]".
- Créez la pull request. Un autre membre de l'équipe devra la valider avant qu'elle soit intégrée.