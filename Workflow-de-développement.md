# Prérequis
- [Créer un compte GitHub](https://github.com/)
- Téléchargez et installez au choix [GitHub Desktop](https://desktop.github.com/), [GitKraken](https://www.gitkraken.com/), [Git](https://git-scm.com/) ou un équivalent. On utilisera GitHub Desktop pour ce tuto.
- Demandez l'accès au répo privé [Alliance-Assets](https://github.com/Byak0/Alliance-Assets) à @Byako

___

# Mettre en place l'environnement de travail
Alliance est découpé en 2 parties :
- Les assets, sur le répertoire privé [Alliance-Assets](https://github.com/Byak0/Alliance-Assets)
- Le code, sur le répertoire public [Alliance](https://github.com/Byak0/Alliance)

Vous avez besoin de ces 2 parties pour faire fonctionner Alliance correctement.
## 1) Récupérer les assets sur le répertoire privé "Alliance-Assets"
- Ouvrez GitHub Desktop et connectez-vous à votre compte GitHub.
- Cliquez sur "File > Clone Repository", et sélectionnez le répertoire Byak0/Alliance-Assets.
- Une fois que tout est téléchargé, une pop-up apparait pour initialiser Git LFS. Cliquez sur Accepter.
- Cliquez sur "Show in Explorer" pour voir les fichiers dans l'explorateur.
- Exécutez le fichier "Deploy.cmd" et suivez les instructions.
## 2) Récupérer le code sur le répertoire public "Alliance"
- Clonez la branche "dev" de [Alliance](https://github.com/Byak0/Alliance) depuis Visual Studio
- Faites un build de la solution
## 3) C'est prêt !
- Dans Visual Studio, lancez le jeu en démarrant le projet "Alliance.Client"
- Dans une autre instance de Visual Studio, lancez le serveur en démarrant le projet "Alliance.Server" (plus d'infos dans **[Héberger votre propre serveur](https://github.com/Byak0/Alliance/wiki/H%C3%A9berger-un-serveur)**)

___

# Contribuer au code
## 1) Faites vos modifications
- Créez votre propre branche de travail basée sur la branche "dev".
- Faites vos modifications.
- Faites un build de la solution. Vos modules Client et Serveur seront automatiquement mis à jour.
- Dans Visual Studio, lancez les projets "Alliance.Client" et "Alliance.Server" pour tester vos modifications.
- Commitez et poussez vos changements.
## 2) Fusionner vos modifications avec la branche dev
- Allez sur le répo [Alliance](https://github.com/Byak0/Alliance).
- Cliquez sur "[Pull requests](https://github.com/Byak0/Alliance/pulls)" > "[New pull request](https://github.com/Byak0/Alliance/compare)".
- Sélectionnez "base: dev" et "compare: [votre branche]".
- Créez la pull request. Un autre membre de l'équipe devra la valider avant qu'elle soit intégrée.