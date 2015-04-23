# Présentation

Clementine est un logiciel libre sous [licence MIT](http://en.wikipedia.org/wiki/MIT_License).

C'est un [framework MVC](http://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) découpé en modules faiblement couplés.

# Principes de base

## Initialisation et routage

Par défaut, toutes les URL sont capturées (grâce au fichier `.htaccess`) et passées au framework.

La fonction `Clementine::run()` est appelée automatiquement. Elle va charger le framework et router les URL au sein de l'application.

Les URL sont découpées selon le schéma suivant : 

`http://www.monsite.com/`**{$controleur}**`/`**{$action}**

#### Valeurs par défaut
> Si l'URL ne permet pas de déterminer la valeur de {$controleur} ou {$action}, la valeur 'index' sera utilisée par défaut.

**Remarque**
> On peut aussi utiliser des URL réécrites. Voir la page sur l'utilisation de l'objet [[ClementineRequest|ClementineRequest]] à ce sujet


### Contrôleurs

À partir ce découpage, le framework va lancer le **contrôleur** de l'application de la manière suivante : 
```php
$controller = new {$Controleur}Controller(...);
$controller->{$action}Action(...);
```

En savoir plus sur l' [[arborescence et les conventions concernant les contrôleurs|Arborescence et conventions#contrôleurs]]

### Vues

Après avoir exécuté le contrôleur de l'application, le framework va automatiquement _inclure_ la **vue** correspondante en lui transmettant : 
- les données qu'il a stocké dans `$this->data`
- l'objet `$request` qu'il a lui même reçu
```php
$this->getBlock("$controleur/$action", $this->data, $request);
```

**Remarque**
> Les vues sont généralement constituées plusieurs blocs inclus. On les appelle donc plus souvent "blocks" que "vues".

En savoir plus sur l' [[arborescence et les conventions concernant les vues|Arborescence et conventions#vues]]


### Modèles

Les **modèles** servent à manipuler des objets métier.
Généralement, le contrôleur y fait appel de la manière suivante : 
```php
$usersModel = $this->getModel('users');
$usersModel->needPrivilege('can_do_something');
```

Les modèles peuvent être appelés depuis un contrôleur, une vue, un autre modèle ou un helper.

En savoir plus sur l' [[arborescence et les conventions concernant les modèles|Arborescence et conventions#modèles]]


### Helpers

Les **helpers** sont des ensembles de fonctions réunies par thème.
On peut appeler des fonctions issues de **helpers** ainsi : 
```php
$errorsHelper = $this->getHelper('errors');
$errorsHelper->register_err(...);
```

Les helpers peuvent être appelés depuis un contrôleur, une vue, un modèle ou un autre helper.

En savoir plus sur l' [[arborescence et les conventions concernant les modèles|Arborescence et conventions#modèles]]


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

### Gestion des requêtes HTTP avec ClementineRequest

Les données de `$_GET`, `$_POST`, `$_SESSION`, `$_COOKIE`, ou `$_REQUEST` sont mises à disposition au travers d'un objet [[ClementineRequest|ClementineRequest]].

Vous devriez utiliser cet objet plutôt que ces tableaux pour que votre code soit davantage réutilisable.