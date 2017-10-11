# Tests automatisés

Les tests automatisés sont exécutés avec [PHPUnit](https://phpunit.de/).

## Usage 

```bash
Run all tests:
    phpunit [--phpunit-options] index.php "http://www.site.com" ["id=1&query=string"] [--test-options]
Run one test:
    phpunit [--phpunit-options] tmp/tests/someTest.php "http://www.site.com" ["id=1&query=string"] [--test-options]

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

### Générer une base de données de tests

Certains tests automatisés nécessitent l'utilisation d'une base de données.

On peut faire générer automatiquement une base de données de tests (par copie de la base de données de production).

Pour cela, renseigner les accès à la base de données de tests dans le fichier `app/local/site/etc/config.ini`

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
phpunit index.php "https://monsite.com" --init-testdata
```

Par défaut, les tests réutilisent la base de données de tests existante.

Pour forcer la réinitialisation de la base de tests pour chaque test on peut utiliser l'option `--always-init-testdata` (voir [gérer la base de données](#gérer-la-base-de-données)).


### Exécuter tous les tests automatisés

On peut lancer les tests automatisés sur un site avec la commande : 

```bash
phpunit index.php "https://monsite.com"
```

L'exécution s'arrêtera au premier échec rencontré.


### Lancer une classe de tests spécifique

Après avoir initialisé les données de tests, on peut lancer une classe de tests en particulier : 

```bash
phpunit tmp/tests/dbTest.php "https://monsite.com"
```


## Écrire des tests

### Écrire une classe de tests

#### Gérer la base de données

Tests nécessitant la base de données

#### Fonctions spéciales

setUpBeforeClass
setUp
tearDownAfterClass
tearDown

setUpTestDB


### Surcharger une classe de tests existante
