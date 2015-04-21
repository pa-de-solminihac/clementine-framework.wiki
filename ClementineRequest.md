# ClementineRequest

Récupérer un objet `$request` : 

```php
$request = $this->getRequest();
```

Les données de `$_GET`, `$_POST`, `$_SESSION`, `$_COOKIE`, ou `$_REQUEST` sont mises à disposition au travers d'un objet de la classe `ClementineRequest`.

On les retrouve  dans l'objet `$request` : 
```php
Clementine::dump($request->GET);
Clementine::dump($request->POST);
Clementine::dump($request->SESSION);
Clementine::dump($request->COOKIE);
Clementine::dump($request->REQUEST);
```

## Fonctions de base

Récupérer des valeurs dans `$_GET`, `$_POST`, `$_SESSION`, `$_COOKIE`, ou `$_REQUEST`

```php
$request->get('int', 'id_user');
$request->post('string', 'username');
...
```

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
