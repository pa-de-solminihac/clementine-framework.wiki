# L'héritage dans Clémentine

Le framework met en oeuvre de l'héritage au niveaux suivants : 
- modèles
- vues
- contrôleurs
- helpers
- fichiers de configuration
- parties de modules ou modules entiers

## le principe des overrides

Avec Clementine, l'héritage n'est jamais gravé dans le marbre. 

Ainsi, si on a un module `kittens` et un module `animals`, on écrira jamais :  
```php
// exemple de ce qu'il ne faut pas faire
class Animals
class Kittens extends Animals
```

À la place, on écrit : 
```php
class Animals extends Animals_Parent
class Kittens extends Kittens_Parent
```

Alors, Clementine comprendra automatiquement que 
```php
class Kittens_Parent extends Animals
```

Ainsi, chaque module de Clementine est comme un calque dans une image Photoshop.

Cela permet d'avoir des modules faiblement couplés. Ainsi, on pourra toujours intercaler un module entre `kittens` et `animals`, sans rien changer dans le code de ceux-ci, en créant un module `cats` par exemple : 
```php
class Cats extends Cats_Parents
```

Alors, Clementine comprendra automatiquement que : 
```php
class Kittens extends Cats
class Cats extends Animals
```

C'est le framework qui définit l'héritage entre les classes. Pour qu'il le fasse dans le bon ordre, on va l'aider en affectant un poids à chaque module, grâce au fichier `etc/module.ini` de chacun : 

- `app/local/kittens/etc/module.ini`
```ini
version=1.0
weight=0.6
```
- `app/local/animals/etc/module.ini`
```ini
version=1.0
weight=0.5
```

Ce poids (`weight=`) est utilisé par Clémentine pour définir l'ordre dans lequel les classes héritent les unes des autres.

C'est ainsi qu'on peut injecter un module **entre** `kittens` et `animals` : 
- `app/local/cats/etc/module.ini`
```ini
version=1.0
weight=0.55
```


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