# Tests automatisés

Les tests automatisés sont exécutés avec [PHPUnit](https://phpunit.de/).

## Lancer les tests

### Exécuter tous les tests automatisés

```bash
# phpunit [--phpunit-options] index.php "http://www.site.com" ["id=1&query=string"] [--test-options]
phpunit index.php "https://monsite.com"
```

Les tests s'arrêteront au premier échec rencontré.

#### Générer une base de données de tests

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
phpunit index.php "https://monsite.com" --init-testdb
```

Par défaut, les tests réutilisent la base de données de tests existante.

Pour forcer la réinitialisation de la base de tests pour chaque test on peut utiliser l'option `--always-init-testdb` (voir [gérer la base de données](#gérer-la-base-de-données)).


### Lancer une classe de tests spécifique
```bash
# phpunit [--phpunit-options] tmp/tests/someTest.php "http://www.site.com" ["id=1&query=string"] [--test-options]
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
