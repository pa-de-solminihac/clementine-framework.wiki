# Debug et gestion d'erreurs

## Erreurs utilisateur

Pour une gestion d'erreurs utilisateur, on pourra utiliser le [module errors](https://github.com/pa-de-solminihac/clementine-framework-module-errors), qui permet aux modules de gérer des flux d'erreurs (par exemple une série d'erreurs sur les champs d'un formulaire).

## Erreurs PHP
On peut utiliser à la fois `trigger_error()` et les exceptions. Les exceptions non gérées seront capturées par le gestionnaire d'erreurs de Clémentine.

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

> lorsque le debug est activé avec affichage des erreurs, certaines optimisations sont désactivées pour faciliter le développement (par exemple : on désactive la mise en cache dans APC des chemins vers les fichiers source)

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

## Dump

Utiliser `Clementine::dump()` pour faire un dump lisible d'une variable quelconque (cela utilise la fonction PHP [var_export](http://php.net/manual/fr/function.var-export.php)).

## Logs et suivi des erreurs

Utiliser `Clementine::log($object)` à la place de l'habituel `error_log()` vous permettra de logguer n'importe quel objet.

> Pour une meilleure lisibilité du log, `Clementine::log()` peut prendre un deuxième paramètre `$color` : 'red', 'green', 'blue'... la liste des couleurs possbiles est configurée dans `Clementine::$config['clementine_shell_colors']`

On peut suivre le fichier de log avec un traditionnel
```bash
tail -F /path/to/writable/file.log
```

> Note : sur certaines configurations de terminal, les codes couleur ne sont pas interprétés correctement, on peut contourner le problème ainsi : 
> ```bash
> tail -F /path/to/writable/file.log | sed -u "s/\\\n/\n/g" | sed -u "s/\\\x1b\[/\x1b\[/g"
> ```

Exemple d'utilisation avec les requêtes SQL

Le [module db](https://github.com/pa-de-solminihac/clementine-framework-module-db) permet de logguer toutes les requêtes SQL et propose quelques facilités pour les suivre. Voir la section [[Base de données|Base-de-données#tags-et-debug]]