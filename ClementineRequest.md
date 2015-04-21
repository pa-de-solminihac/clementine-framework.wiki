# ClementineRequest

Les données de `$_GET`, `$_POST`, `$_SESSION`, `$_COOKIE`, ou `$_REQUEST` sont mises à disposition au travers d'un objet de la classe `ClementineRequest`.

Un objet `$request` est systématiquement injecté dans les contrôleurs et les vues. S'il est nécessaire ailleurs, on peut toujours le récupérer ainsi : 
```php
$request = $this->getRequest();
```

## Accéder aux données 

### Tableaux

On retrouve les données de la requête dans les tableaux suivants de l'objet `$request` : 
```php
Clementine::dump($request->GET);
Clementine::dump($request->POST);
Clementine::dump($request->SESSION);
Clementine::dump($request->COOKIE);
Clementine::dump($request->REQUEST);
```

Ces données sont filtrées par le framework de manière à éliminer la friction causée par le paramètre PHP `magic_quotes_gpc`.


### Wrappers

Généralement, il est préférable de manipuler ces tableaux au travers de leurs wrappers éponymes. Ainsi, pour récupérer des valeurs dans `$_GET`, `$_POST`, `$_SESSION`, `$_COOKIE`, ou `$_REQUEST` on utilise : 

```php
$request->get('int', 'id_user');
$request->post('string', 'username');
...
```

Ces wrapper prennent les paramètres suivants : 
- **type** (obligatoire) : type PHP dans lequel sera castée la valeur récupérée.
  - par défaut, les données de type `string` sont filtrées par `strip_tags()`.
  - pour récupérer du code HTML, on disposera du type supplémentaire `html` (seul le code javascript sera alors filtré). 
   - pour accéder aux données sans filtrage, on utilisera directement les tableaux `$request->GET`/`POST`/etc...  
- **key** (obligatoire) : la clé de tableau associatif permettant d'accéder à la valeur souhaitée
- __$options__ : un tableau d'options supplémentaires : 
  - `ifset`
  - `ifnotset`

## Réécriture d'URLs

### Tables de correspondance

```php
$request->map_url();
```
ou
```php
$request->canonical_url();
```

### Réécriture avancée

Utiliser le hook `before_request`
