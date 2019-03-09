# Options
```php 
ErrorHandler::init($options = []);
```
A l'initialisation, il est nécessaire de passer en paramètres un tableau d'options pour définir la façon dont vous allez utiliser cette classe, sans quoi une _LogicException_ sera lancée.

```php
$options = [
  "logDir" => "/log", // Le chemin du dossier contenant les logs
];
 ```
**`logDir`**
 Chaîne de caractères selon votre choix. Si un slash est renseigné en fin de chaîne, il sera ignoré (_Ex: "/private/log", "/log", "/engine/error/log/", ..._) 