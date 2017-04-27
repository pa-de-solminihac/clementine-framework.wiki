# [DB module](https://github.com/pa-de-solminihac/clementine-framework-module-db)

Ce module sert à l'abstraction de base de données. Il fournit principalement des wrappers :
- fonctions `mysqli_*` 

Il fournit aussi quelques fonctions utilitaires :
- `foreign_keys` : renvoie les clés étrangères d'une table
- `distinct_values` : renvoie toutes les valeurs distinctes d'un champ
- `enum_values` : renvoie les valeurs possibles d'un champ enum
- `tag` / `untag` : tag / untag toutes les prochaines requêtes qui seront exécutées (pour faciliter le debug)


## Configuration
```ini
[module_db]
log_queries=0  ; mettre à 1 pour log toutes les requêtes SQL avec la fonction error_log
use_apc=1      ; mettre à 1 pour utiliser le cache APC
sql_no_cache=0 ; mettre à 1 pour forcer la désactivation du cache MySQL en préfixant automatiquement les requêtes par SQL_NO_CACHE
```

## Requêtes taggées et debug
Avec ce module, on peut taguer toutes les requêtes exécutées entre 2 points du code :
```php
$this->getModel('db')->tag('red');
...
$this->getModel('db')->untag();
```

Cela affectera un tag aux requêtes qui sont logguées ou affichées dans le tableau de debug.

Un **tag** peut être une _valeur spéciale_ ou un _texte_ :
- les _valeurs spéciales_ seront traduites en couleurs dans le log d'erreurs. _Valeurs : `blue`, `err`, `error`, `fatal`, `green`, `info`, `orange`, `red`, `warn`, `warning`, `yellow`_
- un texte sera affiché tel quel. On peut s'en servir pour filtrer le log d'erreurs avec `grep`. On peut aussi utiliser les 2 paramètres `opening_tag` et `closing_tag` avec du code HTML pour mettre en évidence certaines requêtes dans le tableau d'erreurs.


## Mises à jour de la base de données

On publier les migrations de la base de données dans des fichiers de la forme suivante :
`app/local/site/upgrades/n+1.php` (la valeur de n+1 est à déterminer selon les explications fournies ici https://github.com/pa-de-solminihac/git-workflow#mises-%C3%A0-jour-de-la-base-de-donn%C3%A9es)

```php
<?php
/**
 * Script non interactif de mise à jour
 */

// deja appele par l'installer
// $db->beginTransaction();

$requetes = array (
    'UPDATE ...',
    'UPDATE 2 ...',
);
// execute les requetes une par une et rollback au moindre plantage
foreach ($requetes as $sql) {
    if (!$db->prepare($sql)->execute()) {
        $db->rollBack();
        return false;
    }
}

// deja appele par l'installer
// $db->commit();

return true;
```

On lance ensuite l'installeur, qui appliquera les fichiers de mise à jour dans l'ordre alphabétique (donc chronologique selon le nom de fichiers adopté ici).

**Remarque**

> Il est tout à fait envisageable d'ajouter dans ces scripts des modifications qui affecteraient autre chose que la base de données...

## Utiliser plusieurs bases de données

Il est possible d'utiliser de multiples bases de données en même temps. 

Pour cela, il suffit d'utiliser l'adoption : 

```ini
[clementine_inherit]
nouvelledb=db
```

Puis créer le fichier model `app/local/site/model/siteNouvelledbModel.php` :  

```php
<?php
class nouvelledbNouvelledbModel extends nouvelledbNouvelledbModel_Parent
{
}
```

Et enfin configurer les accès à la nouvelle db : 

```ini
[clementine_nouvelledb]
host=...
name=...
user=...
pass=...
```

On peut alors utiliser la nouvelle base de données : 
```php
$this->getModel('nouvelledb')->query('SHOW TABLES')->fetch_all();
```