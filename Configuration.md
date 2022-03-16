# Configuration
Vous trouverez toutes les informations pour configurer le bot\
**Pour configurer le configurer,il faut utiliser des variables d’environnement stocker dans le fichier .env**

## Token
Pour se connecter au bot,il faut un token,pour le trouver vous devez allez sur le portail développeur discord\
TOKEN: token du bot discord

![token img](https://i.imgur.com/l1SpdAO.png)

## Application id
Pour ajouter des commandes sur le bot\
APPLICATIONID:application id(https://discord.com/developers/applications/applicationId/information => "application id")

![application id](https://i.imgur.com/CMfwQpG.png)

## Client id
Pour ajouter des commandes sur le bot
CLIENTID:client id du bot(https://discord.com/developers/applications/applicationId/oauth2/general => "client id")

![client id](https://i.imgur.com/mq7N0r3.png)

## Guild id
Serveur utiliser pour déployer les commandes instantanément(**pour le mode développement uniquement,il est pas obligatoire quand vous lancer le bot si vous voulez le lancer en mode production**)\
GUILDID:id de la guild de test(pour le mode DEV)

## Role
### rule role
RULEROLE:id du role à donner lors de la pressions du bouton "accepter les règles"
### dev role
DEVROLE:id du role developpement(select-role)
### commu role
COMMUROLE:id du role communauter(select-role)
### gaming role
GAMINGROLE:id du role gaming(select-role)
### parent id
PARENTID:id de la catégorie pour la création de ticket\
### mode
MODE:PROD | DEV(mode du bot)

## Résumer
Votre fichier de variable d'environnement devrais ressembler à sa:
![env resume file](https://i.imgur.com/35dq0AW.png)
# Remarque
Toute les données ici sont fictive\
**Pour le mode de production(mode par défaut) il faut attendre au maximum 1h le temps que toutes les commandes soit mis an place sur tout les serveurs**