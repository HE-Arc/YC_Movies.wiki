# SSH

1. Dans le dossier `.ssh`, créer ou modifier le fichier `config`
1. Mettre la configuration, exemple : 
```
Host server_srvz
  HostName srvz-web-app.he-arc.ch
  User matthieu
  Port 2201
  IdentityFile C:\...\id_rsa
```

# Variables d'environnement 
 ajouter de manière permanente des variable d'environnement : 
## En local, (env. de dév.) avec gitbash

1. Dans gitbash, aller dans dossier 'home' et créer ou modifier le fichier `.bashrc`
1. Ajouter des exports, exemple : 
```
export USERNAME='matthieu'
export GROUPNAME=...
```

## Sur srvz (env. de prod.)

Les variables d'environnement  de puma se trouvent dans `/etc/container_environnement/`.
Il s'agit d'un fichier par variable. Créez un fichier pour chaque nouvelle variable et simplement mettre le contenu de la variable dans le fichier. Exemple : 
```
sudo touch RECAPTCHA_SITE_KEY
sudo nano 
etc ...
```




# Sources

* [config ssh](https://www.cyberciti.biz/faq/create-ssh-config-file-on-linux-unix/)
* [env. var. gitbash 1](http://stackoverflow.com/questions/34169721/set-an-environment-variable-in-git-bash)
* [env. var. gitbash 2](https://superuser.com/questions/602872/how-do-i-modify-my-git-bash-profile-in-windows)
* [env. var. srvz](/HE-Arc/YC_Movies/issues/7)

