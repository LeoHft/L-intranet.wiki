## Environnement : 
1) Installer `git`, `docker` et `docker compose V2` sur votre machine
2) cloner le projet : `git clone https://github.com/LeoHft/L-intranet.git`
3) Se déplacer dans le projet

### Si vous êtes sur Linux : 
Transformez le fichier configure.sh en exécutable : `chmod +x .\configure.sh` puis exécutez le : `.\configure.sh`

Puis suivez simplement les instructions du script de configuration


### Si vous êtes sur Windows : 
Exécutez le fichier `configure.ps1`

Puis suivez simplement les instructions du script de configuration

## Informations : 
Le JWT:SECRET qui est la chaine de caractère permettant de chiffrer les token JWT est regénéré à chaque recréation de l'image backend. 

Le mot de passe de la base de donnée est regénéré aléatoirement à chaque configuration du projet via le ./configure.sh ou ./configure.ps1

URL pour tester le backend : `https://localhost:8443/api/test`

## Accès à la page web : 
### Si vous êtes en mode dev : 
1) Accédez à l'application depuis l'URL `https://localhost:8443` 

### Si vous êtes en mode prod : 
1) Accédez à l'application depuis l'URL `https://${domain}:8443`
 
2) Depuis la page de connexion entrez l'email : `admin@example.com` et le mot de passe : `password`
3) créez vous votre propre compte en mode `admin` depuis l'interface de management des users dans `AdminDashboard` puis supprimez le compte d'utilisateur `admin`. 
4) Connectez vous à votre compte d'admin définitif et configurez le projet.

