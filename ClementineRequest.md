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
  - les données de type `string` sont filtrées par `strip_tags()`.
  - pour récupérer du code HTML, on disposera du type supplémentaire `html` (seul le code javascript sera alors filtré). 
   - pour accéder aux données sans filtrage, on utilisera directement les tableaux `$request->GET`/`POST`/etc...  
- **key** (obligatoire) : la clé de tableau associatif permettant d'accéder à la valeur souhaitée
- __$options__ : un tableau d'options supplémentaires : 
  - `ifset` : valeur à récupérer à la place du paramètre demandé si celui-ci __existe bien__ dans `$array`
  - `ifnotset` : valeur à récupérer à la place du paramètre demandé si celui si __n'existe pas__ dans `$array`
  - `non_vide` : si `$array[$key] == ''` et que ce paramètre est positionné, on considère que `!isset($array[$key])`. On renvoie donc `$ifnotset` le cas écheant.
  - `trim` : `0` => pas de trim, `1` => trim normal, `2` => trim violent (supprime aussi tous les retours à la ligne).
  - `striptags` : `0` => pas de strip_tags, `1` => strip_tags, `'<p><a>'` => liste des tags autorisés (strip tous les autres)


## Réécriture d'URLs

On peut utiliser le hook `before_request` pour réécrire les URL. 

Depuis ce hook, on peut appeler : 
- `$request->map_url()` : pour rediriger à la manière de `RewriteRule` (avec un pattern, une destination et un code HTTP optionnel)
- `$request->canonical_url()` : pour rediriger une URL de manière canonique (afin d'éviter le duplicate content)


## Méthodes d'invocation

`$request->METHOD` indique la méthode HTTP utilisée : `GET`, `POST`, `HEAD`, `OPTIONS`...

`$request->INVOCATION_METHOD` indique la méthode d'invocation de PHP : 
- `'URL'` : cas général, lorsque l'application est appelée depuis une URL
- `'CLI'` : lorsque l'application est invoquée en ligne de commande

### Invocation en ligne de commande

Pour invoquer l'application en ligne de commande : 
```bash
$ php index.php "http://www.site.com" "ctrl[/action]" "[id=1&query=string]"
```

C'est utile dans le cas d'une [[tâche CRON|Tâches CRON]] par exemple.
