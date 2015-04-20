# Fonctionnement MVC

## Clementine::run();

Par défaut, toutes les URL sont capturées par le fichier `.htaccess` et gérées par Clémentine.

Elles sont découpées ainsi : http://www.monsite.com/{$controleur}/{$action}

Clémentine va alors passer la main à votre code de la manière suivante : 
```php
$controller = new {$controleur}Controller(...);
$controller->{$action}Action(...);
```

Lorsque le framework reprend la main, il va automatiquement inclure la vue correspondante : 
```php
$this->getBlock("$controleur/$action");
```

Votre contrôleur pourra mettre à disposition de la vue des **données** en les stockant dans un tableau `$this->data`. Ces **données** seront visibles dans la vue sous le nom `$data`.

## Fonctions usuelles

* ```$this->getModel()``` et ```$this->getHelper()```

* ```$this->getController()``` et utilité de ```$this->data```

* ```$this->getBlock()``` ou ```$this->getBlockHtml()```
recoit dans ```$data``` le tableau ```$this->data``` peuplé par le controleur
recoit dans ```$request``` l'objet ```ClementineRequest```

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
