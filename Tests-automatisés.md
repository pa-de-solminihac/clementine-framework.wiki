# Tests automatisés

Les tests automatisés sont exécutés avec [PHPUnit](https://phpunit.de/), en version 9. Les versions ultérieures ne sont pas encore supportées.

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

## Écrire des tests

### Où se trouvent les classes de tests

Les classes de tests se trouvent dans le dossier `/test/` d'un module. 

Ce sont des classes de test PHPUnit classiques, mais au lieu d'hériter directement de la classe `PHPUnit_Framework_TestCase` elles doivent hériter de leur classe `_Parent` virtuelle comme d'habitude avec Clementine.

Cela permet de disposer des fonctions d'initialisation de la base de données de test, et de rendre les tests surchargeables.

Par exemple, les tests du module ORM sont définis dans `app/share/orm/test/ormOrmTest.php` : 
```
class ormOrmTest extends ormOrmTest_Parent
{
   (...)
}
```

### Surcharger une classe de tests existante

Pour surcharger la classe de test `orm` il suffit de l'étendre, par exemple dans un fichier `app/local/site/test/siteOrmTest.php` : 
```
class siteOrmTest extends siteOrmTest_Parent
{
    (...)
}
```

D'une manière générale, les tests sont hérités.

Ainsi, on ne surchargera généralement pas directement la classe de test `orm`, mais on l'étendra dans un module qui en hérite. Par exemple, on peut définir des tests supplémentaires en créant `app/local/site/test/siteUsersTest.php` : 
```
class siteUsersTest extends siteUsersTest_Parent
{
    // users hérite de crud, qui hérite d'orm
    // donc tous les tests d'orm seront appelés sur users si on crée ce fichier
}
```

### Gérer la base de données

Pour les tests nécessitant d'utiliser la base de données, il faut dire à Clementine d'utiliser la base de données de test à la place de la base de données habituelle.

On utilise pour cela la fonction `setUpTestDB()`, qu'on appelle dans la fonction PHPUnit `setUpBeforeClass` : 
```
class fooFooTest extends fooFooTest_Parent
{
    public static function setUpBeforeClass()
    {
        static::setUpTestDB();
        return parent::setUpBeforeClass();
    }
}
```

Si on souhaite réinitialiser la base de données de test pour chaque test, on utilisera la fonction PHPUnit `setUp` à la place de `setUpBeforeClass`, et on prendra soin d'utiliser le paramètre `--always-init-testdata` lors de l'appel des tests.

