# L'héritage dans Clémentine

Le framework met en oeuvre de l'héritage au niveaux suivants : 
- modèles
- vues
- contrôleurs
- helpers
- fichiers de configuration
- parties de modules ou modules entiers

## Héritage entre modules découplés

Avec Clementine, l'héritage n'est jamais gravé dans le marbre. 

Ainsi, si on a un module `kittens` et un module `animals`, on écrira jamais :  
```php
// exemple de ce qu'il ne faut plus faire
class Animals
class Kittens extends Animals
```

À la place, on écrit : 
```php
// exemple de ce qu'il faut faire à la place
class Animals extends Animals_Parent
class Kittens extends Kittens_Parent
```

En se basant sur le **poids des modules**, Clementine déterminera automatiquement que 
```php
class Kittens_Parent extends Animals
```

En fait, chaque module de Clementine est comme un calque dans une image Photoshop. On pourra toujours intercaler un module entre `kittens` et `animals`, sans rien changer dans le code de ceux-ci, en créant un module `cats` par exemple : 
```php
class Cats extends Cats_Parents
```

Toujours en se basant sur le poids des modules, Clementine déterminera automatiquement que : 
```php
class Kittens extends Cats
class Cats extends Animals
```

On n'écrit plus l'ordre des dépendances dans le code, c'est Clémentine qui le détermine en se basant sur le poids.

Cela permet d'avoir des modules très faiblement couplés. 


### Poids d'un module

Comme vu précédemment, c'est le framework qui définit l'héritage entre les classes. Pour qu'il le fasse dans le bon ordre, on va l'aider en affectant un poids à chaque module.

Le poids d'un module est un `float`, compris entre `0` et `1`.

Pour reprendre notre exemple, on définit les poids de chaque module ainsi : 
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

**Remarque**
> Le module `site` a traditionnellement un poids de `0.9`, afin de surcharger tous les autres modules.

### L'adoption

On peut demander à Clémentine de faire hériter un module entier d'un autre module. Cela se fait dans le fichier `etc/config.ini` du module héritant : 
```ini
[clementine_inherit]
animals=crud
```

**Remarque**
> `clementine_inherit` est un raccourci pour : 
> - `clementine_inherit_model`
> - `clementine_inherit_view`
> - `clementine_inherit_controller`
> - `clementine_inherit_helper`
> - `clementine_inherit_config`
> 
> On peut préciser davantage l'héritage souhaité en utilisant ces derniers.

## Surcharger le code

**Lorsqu'on surcharge un élément, notre surcharge s'intègre dans un tout.**

Pour ne pas masquer les éventuelles autres surcharges faites par d'autres modules, il ne faut pas oublier de les appeler dans notre surcharge : 
- pour une fonction (cas des contrôleurs, modèles et helpers), on appellera `parent::`
- pour une vue on appellera `$this->getParentBlock(...)`

### Contrôleurs, modèles, helpers

Pour surcharger le contrôleur de l'URL `http://www.monsite.com/{$controleur}/{$action}` : 
- créer (dans un module de poids plus élevé que celui qu'on veut surcharger) le fichier `ctrl/{$module}{$Controller}Controller.php` ainsi : 
```php
class {$module}{$Controleur}Controller extends {$module}{$Controleur}Controller_Parent
{
    public function {$action}Action($request, $params = null)
    {
        // du code custom avant...
        $ret = parent::{$action}Action($request, $params);
        // ... ou du code custom après
        return $ret;
    }
}
```

C'est le même principe pour les contrôleurs, les modèles et les helpers.


### Surcharger des vues 

- créer (dans un module de poids plus élevé que celui qu'on veut surcharger) le fichier `view/{$dossier}/{$vue}.php` : 
```php
// du code custom avant...
$this->getParentBlock();
// ... ou du code custom après
```


### Surcharger la configuration

- créer (dans un module de poids plus élevé que celui qu'on veut surcharger) un fichier `etc/config.ini` : 
```ini
[section]
cle=valeur
```

**Remarque**
> La lecture des fichiers `.ini` utilise la fonction PHP `parse_ini_file`. Cette fonction est un peu capricieuse avec les retours à la ligne en fin de fichier.
> 
> C'est pourquoi **il vaut mieux toujours laisser une ligne vide a la fin d'un fichier `.ini`**


## Sous-charger le code

Le fonctionnement de l'héritage dans Clementine permet bien sûr de surcharger le code, mais également de le "sous-charger".

En effet, les modules étant fortement découplés, on peut prendre un module existant et le faire hériter d'un autre module.

Par exemple, on peut apporter toutes les fonctionnalités proposées par le module CRUD à un module existant (même un module partagé) en quelques lignes de code seulement.


## Hooks

Clementine définit de base les hooks suivants : 
- `before_request` : généralement utilisé pour mettre en place de l'url rewriting
- `before_first_getController`
- `before_controller_action`
- `before_block_rendering`

### Définir ses propres hooks

Une surcharge c'est un hook avant et un hook après. Si nécessaire, on peut quand même définir des hooks personnalisés.

