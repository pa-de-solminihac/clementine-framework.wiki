# ClementineRequest

## Fonctions de base

Récupérer un objet `$request` : 

```php
$request = $this->getRequest();
```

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