Un système de rôles permet de gérer les permissions et accès à nos outils d'administration.

Les rôles sont définis dans le fichier **Mount & Blade II Dedicated Server\bin\Win64_Shipping_Server\alliance_roles.txt**
![image](https://github.com/user-attachments/assets/69cdfa40-980e-4639-bcaf-54ff3f393b82)

## Les rôles (WIP) :
- **Admin :** Permet l'accès au panneau d'administration (touche K) et le lancement de modes de jeu via Echap
- **Moderator :** _Pas implémenté_
- **Dev :** Accès "sudo", peut nommer des admins en jeu
- **Officer :** Aucun accès particulier, son pseudo devient visible pour les autres joueurs lorsqu'ils appuient sur Alt
- **Commander :** Permet le spawn et le contrôle des bots en PvC
- **Banned :** Banni, ne peut plus rejoindre le serveur

## Attribuer un rôle à un joueur (ou à soi-même) :
- Récupérer l'identifiant interne du joueur  : Connectez-vous à un serveur Alliance et lancez la commande **alliance.get_player_id** dans la console du jeu.
L'identifiant ressemblera à "2.0.0.123456789"
- Dans le fichier **alliance_roles.txt**, renseignez l'identifiant et le nom du joueur dans le rôle souhaité, et sauvegardez le fichier. Le serveur mettra les permissions à jour en temps réel. Exemple :
```xml
  <Devs>
    <Player>
      <Name>Toto le dev</Name>
      <StringId>2.0.0.123456789</StringId>
    </Player>
  </Devs>
```

**Remarque :** Le nom du joueur est uniquement informatif et n'est pas utilisé par le système. Seul le StringId, unique par compte et non modifiable par le joueur, est utilisé pour identifier de manière unique chaque joueur.