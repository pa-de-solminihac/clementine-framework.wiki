# Tests automatisés

Les tests automatisés sont exécutés avec [PHPUnit](https://phpunit.de/).

## Usage 

```bash
Run tests:
    phpunit [--phpunit-options] index.php "http://www.site.com" "<all|[testname]>" ["id=1&query=string"] [--test-options]

Test options:
    --init-testdata
        copy production db to test db
                    Database tests require [clementine_dbtests] database to be up and running
                    Using --init-testdata will create [clementine_dbtests] with data from [clementine_db]
                    Without --init-testdata, tests will use existing [clementine_dbtests] database anyway
    --always-init-testdata
        Recreate [clementine_dbtests] everytime setUpTestDB is run (eg. in phpunit's setUpBeforeClass or setUp functions)
```

## Lancer les tests

### Générer une base de données de test

Certains tests automatisés nécessitent l'utilisation d'une base de données.

On peut faire générer automatiquement une base de données de test (par copie de la base de données de production).

Pour cela, renseigner les accès à la base de données de test dans le fichier `app/local/site/etc/config.ini`

```inifile
[clementine_dbtests]
host="localhost"
name=testdbname
user=testuser
pass=testpass
ignore=table_a_ignorer_1,table_a_ignorer_2
```

On peut alors générer la base de données de test : 

```bash
phpunit index.php "https://monsite.com" db --init-testdata
```

Par défaut, les tests réutilisent la base de données de test existante.

Pour forcer la réinitialisation de la base de tests pour chaque test on peut utiliser l'option `--always-init-testdata` (voir [gérer la base de données](#gérer-la-base-de-données)).


### Exécuter tous les tests automatisés

On peut lancer les tests automatisés sur un site avec la commande : 

```bash
phpunit index.php "https://monsite.com" all
```

L'exécution s'arrêtera au premier échec rencontré.


### Lancer une classe de tests spécifique

On peut lancer une classe de tests en particulier.

Pour lancer les tests du module ORM :  

```bash
phpunit index.php "https://monsite.com" orm
```

### Surcharger une classe de tests existante

## Écrire des tests

### Où se trouvent les tests

Les classes de tests se trouvent dans le dossier `/test/` d'un module. 

Ce sont des classes de test PHPUnit classiques, mais au lieu d'hériter de la classe `PHPUnit_Framework_TestCase` elles doivent hériter de la classe `ClementineTestCase`.

Cela permet de disposer des fonctions d'initialisation de la base de données de test, et de rendre les tests surchargeables.

### Gérer la base de données

Tests nécessitant la base de données

### Fonctions spéciales

setUpBeforeClass
setUp
tearDownAfterClass
tearDown

setUpTestDB

