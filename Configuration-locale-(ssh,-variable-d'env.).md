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

# Variables d'environnement dans gitbash 
Pour ajouter de manière permanente des variable d'environnement dans gitbash : 
1. Dans gitbash, aller dans dossier 'home' et créer ou modifier le fichier `.bashrc`
1. Ajouter des exports, exemple : 
```
export USERNAME='matthieu'
export GROUPNAME=...
```

