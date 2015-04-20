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

# Fonctionnalités pour le debug

## Gestion d'erreurs
On peut utiliser à la fois `trigger_error()` et les exceptions. Les exceptions non gérées seront capturées par le gestionnaire d'erreurs de Clémentine.

Pour une gestion d'erreurs utilisateur, on pourra utiliser le [module errors](https://github.com/pa-de-solminihac/clementine-framework-module-errors), qui permet aux modules de gérer des flux d'erreurs (par exemple une série d'erreurs sur les champs d'un formulaire).

## Rapports d'erreur

Lorsqu'une erreur PHP (notice, warning, fatal, ...) est détectée par le framework, celui-ci génère un rapport d'erreur contenant des informations sur l'erreur elle-même, un aperçu du code qui l'a causée, et des informations sur la requête, la configuration du serveur et du client, une backtrace.

## Options de debug

Les principales options de debug sont les suivantes, on les active dans la section `[clementine_debug]` du `config.ini` :

**enabled** : activer le mode debug (performances moindres...). 
_Valeurs :_ `[0,1]`

**allowed_ip** : adresses IP autorisées à voir les erreurs si `display_errors` est activé. 
_Liste d'adresses IP séparé par des virgules_

**display_errors** : active l'affichage des erreurs
_Valeurs :_ `[0,1]`

**send_errors_by_email** : active l'envoi d'erreurs par email.
_Valeurs :_ `[0,1]`

Le destinataire est celui défini dans 
```ini
[clementine_global]
email_dev=
```

**send_errors_by_email_max** : nombre max de mails d'erreur à envoyer par requête HTTP
_Valeurs :_ `nombre entier`

**log_errors** : log les erreurs avec `error_log()`
_Valeurs :_ `[0,1]`

**error_log** : chemin vers le fichier de log.
_Valeurs :_ `/path/to/writable/file.log`

## Logs et suivi

Utiliser `Clementine::log()` à la place de l'habituel `error_log()` pour logguer n'importe quel objet, avec éventuellement une sortie colorée.

On peut suivre le fichier de log avec un traditionnel
```bash
tail -F /path/to/writable/file.log
```

Exemple d'utilisation avec les requêtes SQL

Le [module db](https://github.com/pa-de-solminihac/clementine-framework-module-db) permet de logguer toutes les requêtes SQL et propose quelques facilités pour les suivre. Voir la section [[Base de données|Base-de-données#tags-et-debug]]