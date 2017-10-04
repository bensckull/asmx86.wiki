# Utiliser GIT (facilement)

## Installation

* [Pour Windows] , c'est tout nouveau, apparemment c'est intuitif et ça fonctionne bien, je vous laisse découvrir !
* [Pour Mac] , c'est tout nouveau, apparemment c'est intuitif et ça fonctionne bien, je vous laisse découvrir !
* Pour (Maître) Linux , le paquet _git_ est nécessaire; voir ci-dessous pour découvrir.

Debian et dérivés:
```Bash
sudo apt-get install git
```
Fedora:
```Bash
sudo yum install git
```

[Pour Windows]: http://windows.github.com
[Pour Mac]: http://mac.github.com
NB: pour Windows et Mac, le tuto s'arrête ici. Pour Linux également, ils existe des logiciels (tig, gitk,...) pour gérer git sans passser (ou presque) par les commandes expliquées dans la suite du tuto.  




### Ajouter le repo et rediriger les push sur le repo commun

```Bash
git clone https://github.com/bensckull/asmx86
cd asmx86
git remote add upstream https://github.com/bensckull/asmx86.git
git fetch upstream
```

## Configuration (Linux)

Quelques étapes de configuration vous seront nécessaire pour pouvoir utiliser Git tranquillement.

### Les couleurs

```Bash
git config --global color.diff auto
git config --global color.status auto
git config --global color.branch auto
```

### Les informations diverses

```Bash
git config --global user.name "Votre nom/pseudo"
git config --global user.email "Votre e-mail utilisé pour vous inscrire sur github"
git config --global credential.helper cache
git config --global credential.helper 'cache --timeout=3600' #garde le mot de passe en cache 3600s après authentification réussie, c'est plus pratique
```

## Utilisation (pour Linux)

En seulement 4 étapes !

1.Mettre à jour le dossier partagé

```Bash
cd "Le chemin vers le dossier cloné"
git pull
```
**Rep tant que "Travail non finit"**

2.Faire un changement (travail)

3.Commiter le changement, càd mise à jour locale (Dire la mise à jour qu'on a effectué lors de nos dernières actions"
```Bash
git commit -a
```
/!\ si un message d'erreur de la forme :
```Bash
Fichiers non suivis:
    nom_fichier_01
    nom_fichier_02
    nom_dossier/
    ...
    - ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `#f03c15`
```

Ajouter les fichiers/dossiers à ajouter sur le repo au commit avec:
```Bash
git add nom_fichier_ou_dossier
```
si tout les fichiers/dossiers listés sont à ajouter:
```Bash
git add -A
```

**Fin rep**

4.Pusher votre travail (Mettre à jour le repo)
```Bash
git push
```

# That's all


