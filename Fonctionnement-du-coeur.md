# Principe de fonctionnement MVC

Clementine est un logiciel libre sous [licence MIT](http://en.wikipedia.org/wiki/MIT_License).

C'est un [framework MVC](http://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) découpé en modules faiblement couplés.

Ce framework met en oeuvre de l'héritage au niveaux suivants : 
- modèles
- vues
- contrôleurs
- helpers
- fichiers de configuration
- parties de modules ou modules entiers


## Initialisation et routage

Par défaut, toutes les URL sont capturées (grâce au fichier `.htaccess`) et passées au framework.

La fonction `Clementine::run()` est appelée automatiquement. Elle va charger le framework et router les URL au sein de l'application.

Les URL sont découpées selon le schéma suivant : 

`http://www.monsite.com/`**{$controleur}**`/`**{$action}**

#### Valeurs par défaut
> Si l'URL ne permet pas de déterminer la valeur de {$controleur} ou {$action}, la valeur 'index' sera utilisée par défaut.

### Contrôleurs

À partir ce découpage, le framework va lancer le **contrôleur** de l'application de la manière suivante : 
```php
$controller = new {$Controleur}Controller(...);
$controller->{$action}Action(...);
```

#### Conventions

Par convention, les contrôleurs sont définis : 
- dans un fichier : 
`ctrl/`_{$module}_**{$Controleur}**`Controller.php`
- comme ceci : 
```php
class {$module}{$Controleur}Controller extends {$module}{$Controleur}Controller_Parent
{
}
```

**Remarque**
> Il faut bien veiller à respecter la casse, aussi bien dans le nom de fichier que dans le nom de la classe.

#### Exemple
Le contrôleur correspondant à l'URL `http://www.monsite.com` : 
- se trouve dans le fichier `app/local/site/ctrl/siteIndexController.php`
- définit la classe **s**ite**I**ndex**C**ontroller ainsi : 
```php
class siteIndexController extends siteIndexController_Parent
{
    public function indexAction($request, $params = null)
    {
        $this->data['name'] = 'Clementine';
    }
}
```

### Vues

Après avoir exécuté le contrôleur de l'application, le framework va automatiquement _inclure_ la **vue** correspondante : 
```php
$this->getBlock("$controleur/$action");
```

**Remarque**
> Les vues sont généralement constituées plusieurs blocs inclus. On les appelle donc plus souvent "blocks" que "vues".


#### Conventions

Le contrôleur pourra mettre à disposition de la vue des **données** en les stockant dans son tableau `$this->data`. Ce tableau sera visible dans la vue sous le nom `$data`.

Par convention, les vues sont définies : 
- dans un fichier : 
`view/`**{$controleur}**`/`**{$action}**`.php`
- comme du code PHP généralement procédural, du HTML, du Javascript... 


### Modèles

Les **modèles** servent à manipuler des objets métier.
Généralement, le contrôleur y fait appel de la manière suivante : 
```php
$usersModel = $this->getModel('users');
$usersModel->needPrivilege('can_do_something');
```

Les modèles peuvent être appelés depuis un contrôleur, une vue, un autre modèle ou un helper.

#### Conventions

Par convention, les modèles sont définis : 
- dans un fichier : 
`model/`_{$module}_**{$Modele}**`Model.php`
- comme ceci : 
```php
class {$module}{$Modele}Model extends {$module}{$Modele}Model_Parent
{
}
```


### Helpers

Les **helpers** sont des ensembles de fonctions réunies par thème.
On peut appeler des fonctions issues de **helpers** ainsi : 
```php
$errorsHelper = $this->getHelper('errors');
$errorsHelper->register_err(...);
```

Les helpers peuvent être appelés depuis un contrôleur, une vue, un modèle ou un autre helper.


#### Conventions

Par convention, les helpers sont définis : 
- dans un fichier : 
`model/`_{$module}_**{$Helper}**`Model.php`
- comme ceci : 
```php
class {$module}{$Helper}Helper extends {$module}{$Helper}Helper_Parent
{
}
```


### Fichiers de configuration

Les modules du site peuvent être configurés au moyen des fichiers `etc/config.ini`.

Il s'agit de fichiers définissant des `[sections]` contenant des couples `clef=valeur`

On peut accéder à la configuration ainsi définie en appelant : 
```php
$config = $this->getModuleConfig('nom_du_module');
```

#### Exemple 

Prenons le fichier `config.ini` suivant : 

```ini
[module_users]
send_account_confirmation=0 ; envoyer des emails de confirmation de creation de compte
```

On peut accéder à la configuration ainsi définie en appelant : 
```php
$config = $this->getModuleConfig('users');

/*
$config = array(
    'module_users' => array(
        'send_account_confirmation' => 0
    )
);
*/
```

## Arborescence

Explications sur le découpage en modules.

Rappels sur `ctrl`, `model`, `helper`, `view`, et `etc`.

Explications sur `lib`, `skin` et son `.htaccess`, et `upgrades`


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