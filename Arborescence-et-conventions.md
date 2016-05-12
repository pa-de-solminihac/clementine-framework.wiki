# Arborescence et conventions

Les fonctionnalités du framework sont réunies dans des modules.

On distingue 2 types de modules : 
- les **modules locaux**, situés dans `/app/local`.
- les **modules partagés**, situés dans `/app/share`, et gérés exclusivement par l'installeur.

**Important**

> Du fait des possibilités de surcharge de Clémentine, ils n'est jamais nécessaire de les modifier. C'est pourquoi il a été décidé que l'installeur puisse les supprimer et recréer à loisir.

**Si vous pensez avoir besoin de modifier un fichier d'un module share, réfléchissez un peu plus, et surchargez le plutôt.**

## Anatomie d'un module

Chaque module est encapsulé dans un dossier, écrit en minuscule, sans caractères spéciaux.

Le code spécifique d'un site se trouvera généralement dans le module local `site`.

Un module peut contenir les dossiers suivants : 
- `ctrl` : contient les classes des contrôleurs
- `model` : contient les classes des modèles
- `helper` : contient les classes des helpers
- `view` : contient les vues
  - `{$controleur}/{$action}.php` contient la vue qui est automatiquement appelée après exécution du contrôleur
  - `dossier/sous_dossier/vue.php` fonctionne aussi, si on appelle `$this->getBlock(`dossier/sous_dossier/vue`, $data, $request)`
- `skin` : contient les fichiers disponibles au chargement par le navigateur, souvent organisés en sous dossiers : `css`, `js`, `images`, `fonts`...
- `lib` : contient les librairies PHP "importées", comme [PHPMailer](https://github.com/PHPMailer/PHPMailer) par exemple
- `upgrades` (seulement pour les modules locaux) : contient les scripts de migration de la base de données. Les scripts de migration des modules partagés sont gérés dans leurs propres dépôts.


## Conventions de nommage

Pour être gérés par Clementine, les fichiers, classes et fonctions doivent respecter les conventions de nommage suivantes.


### Contrôleurs

Par convention, les contrôleurs sont définis ainsi : 
- dans un fichier : 
`ctrl/`_{$module}_**{$Controleur}**`Controller.php`
- comme ceci : 
```php
class {$module}{$Controleur}Controller extends {$module}{$Controleur}Controller_Parent
{
    public function {$action}Action($request, $params = null)
    {
    }
}
```

**Remarque**
> Il faut bien veiller à respecter la casse, aussi bien dans le nom de fichier que dans le nom de la classe.

#### Exemple
Le contrôleur correspondant à l'URL `http://www.monsite.com` : 
- se trouve dans le fichier `app/local/site/ctrl/siteIndexController.php`
- définit la classe **s**ite**I**ndex**C**ontroller avec une action sayhello**A**ction ainsi : 
```php
class siteIndexController extends siteIndexController_Parent
{
    public function sayhelloAction($request, $params = null)
    {
        $this->data['name'] = 'World';
    }
}
```


### Vues

Le contrôleur pourra mettre à disposition de la vue des **données** en les stockant dans son tableau `$this->data`. Ce tableau sera visible dans la vue sous le nom `$data`.

Par convention, les vues sont définies : 
- dans un fichier : 
`view/`**{$controleur}**`/`**{$action}**`.php`
- comme du code PHP généralement procédural, du HTML, du Javascript... 

#### Exemple
La vue pour notre contrôleur `siteIndexController->sayhelloAction()` peut être trouvée dans `app/local/site/view/index/sayhello.php`
```php
echo 'Hello ' . $data['name'];
```


### Modèles

Par convention, les modèles sont définis : 
- dans un fichier : 
`model/`_{$module}_**{$Modele}**`Model.php`
- comme ceci : 
```php
class {$module}{$Modele}Model extends {$module}{$Modele}Model_Parent
{
}
```


### Helpers

Par convention, les helpers sont définis : 
- dans un fichier : 
`helper/`_{$module}_**{$Helper}**`Helper.php`
- comme ceci : 
```php
class {$module}{$Helper}Helper extends {$module}{$Helper}Helper_Parent
{
}
```

## Fonctionnement multisite

Le fonctionnement multisite sans casser la compatibilité ascendante est possible :
- partie commune à tous les sites, en ne changeant rien au fonctionnement actuel
  + modules dans `app/share` et `app/local`
- partie spécifique à chaque site dans `app/monsite1.com`, `app/monsite2.com`, etc...
  + chaque site dispose, en plus de ceux de la partie commune, de ses propres modules dans `app/monsite1.com/share` et `app/monsite1.com/local`
- possibilité d'avoir des alias
  + en créant simplement un fichier vide `app/www.monalias.fr/alias-monsite1.com` on définit `www.monalias.fr` comme alias de `monsite1.com`

__Organisation de l'arborescence__
```bash
# modules communs à tous les sites
app/local
app/share

# modules spécifiques au site ndd1.com
app/ndd1.com/local
app/ndd1.com/share

# modules spécifiques au site ndd2.com
app/ndd2.com/local
app/ndd2.com/share

# déclaration de www.monalias.com comme alias de ndd1.com
app/www.monalias.com/alias-ndd1.com
```

__Constantes__

Le framework définira automatiquement les constantes de base en fonction du site sur lequel on est 
- `__WWW__`
- `__BASE_URL__`
- `__WWW_ROOT__`
- `__SERVER_NAME__`
- `__CLEMENTINE_HOST__`

__Remarques__

- les constantes `__FILES_ROOT_*__` et `__WWW_ROOT_*__` seront comme toujours définies de manière adéquate pour pointer sur chaque module.
- la partie commune à tous les sites fait office de site par défaut (on peut changer ce comportement très facilement cependant)

### Passer d'un monosite à un multisite

En fonctionnement multisite, le module `site` peut exister à la fois dans `app/site1.com/local` et `app/site2.com/local`. On peut ainsi avoir un fichier de configuration différent pour `site1.com` et `site2.com`. Cela permet par exemple de partager la base de code tout en travaillant dans des bases de données séparées. L'installeur chargera le fichier `config.ini` adéquat en se basant sur le nom de domaine depuis lequel il est appelé.

Lorsqu'on veut passer d'un fonctionnement monosite (avec un dossier `app/local/site`) à un fonctionnement multisite (avec `app/site1.com/local/site` et `app/site2.com/local/site`), on ne peut pas avoir `site` à la fois dans la partie commune `app/local` et dans la partie spécifique à une site (`app/site1.com/local`).

Une possibilité dans un tel cas est de renommer le module `app/local/site` en autre chose, par exemple `app/local/common`. Il faudra alors informer l'installeur de cette modification (pour qu'il n'essaye pas de réappliquer les mises à jour de base de données) : 
```sql
UPDATE `clementine_installer_modules` SET `module` = 'common' 
 WHERE `clementine_installer_modules`.`module` = 'site'; 
```