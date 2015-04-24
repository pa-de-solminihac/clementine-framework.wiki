Cette section est destinée à ceux qui voudraient publier des modules Clementine, voire gérer complètement leur propre dépôt ou fork de Clementine.

Elle explique comment les dépôts github sont organisés, comment fonctionnent les outils de packaging et gestion de repository de modules Clementine.


# Organisation des dépôts

## [clementine-framework](https://github.com/pa-de-solminihac/clementine-framework)
arborescence de base d'un projet Clementine.
Doit intégrer la dernière version de l'installeur.

## [clementine-framework-devtools](https://github.com/pa-de-solminihac/clementine-framework-devtools)
outils de packaging des modules

## [clementine-framework-installer](https://github.com/pa-de-solminihac/clementine-framework-installer)
sources de l'installeur

## clementine-framework-module-X
sources du module X.
Les branches seront utilisées pour créer les versions (format N.m), et générer les ZIP

## clementine-framework-module-X-scripts
scripts de mise à jour du module X et dépendances


# [Outils de développement](https://github.com/pa-de-solminihac/clementine-framework-devtools)

## Initialisation d'un dépôt Clementine

Il suffit de copier coller la ligne suivante dans un terminal (et patienter pendant le téléchargement) :

```bash
curl -sS https://raw.githubusercontent.com/pa-de-solminihac/clementine-framework-devtools/master/init_devroot.sh -o init_devroot.sh && chmod u+x init_devroot.sh && ./init_devroot.sh
```

Le script va créer l'arborescence nécessaire dans un dossier __clementine__ et y installer les outils nécessaires à la gestion de votre propre dépôt.

__Performances__ : il est conseillé d'installer [GNU parallel](http://www.gnu.org/software/parallel/) pour que le script puisse lancer les téléchargements en parallèle.

## Arborescence du dépôt

Le développement du framework Clementine est organisé selon une arborescence précise : 

```/repository``` : c'est le repository utilisé par l'installeur des projets Clementine. Il sert à distribuer les modules share. Il est rempli automatiquement par le biais du script ```/devtools/update_repository.sh```

```/modules/*``` : contient les dépots des modules share. Chaque dossier `/modules/`_module_`/` contient 2 sous-dossiers : ```trunk``` pour le dépôt centralisant les développements du module (les releases sont créées parle biais de tags), et ```repository/scripts``` pour le dépôt contenant les scripts d'upgrades ainsi que les informations sur les dépendances du module. 

```/www/install``` : dépôt pour le dévelloppement de l'installeur

```/www/trunk``` : dépôt pour la structure du framework (ie. l'arborescence qu'on créée pour tout nouveau projet Clementine)

```/devtools``` : contient les outils qu'on utilise lors du développement du framework, par exemple pour publier les packages (nouvelle release d'un module/du framework/de l'installeur, synchronisation du repository, et divers outils pour se faciliter la vie)

## Publication d'une nouvelle version d'un module

Pour publier une nouvelle version du module ```users```, dont les sources sont dans le dossier ```/modules/users/trunk``` :

* préciser le numéro de version de la nouvelle version ```N.m``` dans ```etc/module.ini```. (TODO: comment choisir un numéro de version ? ```N``` et ```m``` sont des entiers)
* si la nouvelle version nécessite d'exécuter un script d'upgrade, il faut le créer dans ```/modules/users/repository/scripts/N.m/upgrade.php``` (où ```N.m``` est le numéro de version)
* aller dans le dossier devtools : ```cd ../../../devtools/```
* créer la nouvelle version : ```./create_package.sh users N.m``` (où ```N.m``` est le numéro de version)
* c'est presque fini, il suffit de suivre les indications...

## Mettre à jour le dépot

```bash
# se connecter en ssh au depot
cd devtools
git pull
./update_repository.sh
```


## Troubleshooting

### Supprimer une version __N.m__ d'un module __monmodule__ publiée par erreur
```bash
cd modules/monmodule/trunk
# corriger le numero de version dans etc/module.ini
git tag -d N.m
git push origin :refs/tags/N.m
cd ../repository/scripts
git rm -r versions/N.m
git commit -a versions/N.m
git push
git tag -d N.m
git push origin :refs/tags/N.m
```
Puis il faut mettre à jour le dépot pour qu'il prenne en compte la modif.
