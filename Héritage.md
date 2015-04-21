# L'héritage dans Clémentine

Le framework met en oeuvre de l'héritage au niveaux suivants : 
- modèles
- vues
- contrôleurs
- helpers
- fichiers de configuration
- parties de modules ou modules entiers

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