# Principe de fonctionnement MVC

Clementine est un [framework MVC](http://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller).

Par défaut, toutes les URL sont capturées (grâce au fichier `.htaccess`) et passées au framework.


## Initilialisation et routage

La fonction `Clementine::run()` est appelée automatiquement. Elle va charger le framework et router les URL au sein de l'application.

Les URL sont découpées selon le schéma suivant : 

`http://www.monsite.com/`**{$controleur}**`/`**{$action}**

### Contrôleurs

À partir ce découpage, le framework va lancer le **contrôleur** de l'application de la manière suivante : 
```php
$controller = new {$controleur}Controller(...);
$controller->{$action}Action(...);
```

Les contrôleurs : 
- se trouvent dans les dossiers `ctrl` des modules du site
- sont nommées selon la convention suivante : 
`ctrl/`_{$module}_**{$Controleur}**`Controller.php`
- définissent une classe selon la convention suivante : 
```php
class {$module}{$Controleur}Controller extends {$module}{$Controleur}Controller_Parent
{
}
```

### Transmission des données à la **Vue**

Après avoir exécuté le contrôleur de l'application, le framework va automatiquement _inclure_ la **vue** correspondante : 
```php
$this->getBlock("$controleur/$action");
```

Le contrôleur pourra mettre à disposition de la vue des **données** en les stockant dans son tableau `$this->data`. Ce tableau sera visible dans la vue sous le nom `$data`.

### Modèles

Les **modèles** servent à manipuler des objets métier.
Généralement, le contrôleur y fait appel de la manière suivante : 
```php
$usersModel = $this->getModel('users');
$usersModel->needPrivilege('can_do_something');
```

Les modèles peuvent être appelés depuis un contrôleur, une vue, un autre modèle ou un helper.

### Helpers

Les **helpers** sont des ensembles de fonctions réunies par thème.
On peut appeler des fonctions issues de **helpers** ainsi : 
```php
$errorsHelper = $this->getHelper('errors');
$errorsHelper->register_err(...);
```

Les helpers peuvent être appelés depuis un contrôleur, une vue, un modèle ou un autre helper.


## La configuration

Dans les fichiers ```config.ini```, qui se surchargent en suivant l'ordre défini par le poids des modules, et détaillé dans la section ** Modules chargés (et poids)** du tableau de debug.

# L'héritage dans Clémentine

## le principe des overrides

calques à la Photoshop

## surcharger proprement

pour que les modules restent découplés

```php
public function indexAction($request, $params = null)
{
    // du code custom avant...
    $ret = parent::indexAction($request, $params);
    // ... ou du code custom après
    return $ret;
}
```

## spécificité pour les blocks 

```php
$this->getParentBlock();
```

## hooks basiques

- before_request : généralement utilisé pour mettre en place de l'url rewriting
- before_first_getController
- before_controller_action
- before_block_rendering

## l'adoption

Héritage de modules entiers par le fichier ```config.ini```


# ClementineRequest

```php
$this->getRequest()
$request->get('int', 'id_user'); // get, post, cookie, session, request...
$request->map_url() // et $request->canonical_url()
```