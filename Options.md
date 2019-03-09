# Options
```php 
ErrorHandler::init($options = []);
```
A l'initialisation, il est nécessaire de passer en paramètres un tableau d'options pour définir la façon dont vous allez utiliser cette classe, sans quoi une _LogicException_ sera lancée.

```php
$options = [
  "logDir" => "/log", // Le chemin du dossier contenant les logs
  "formats" => [
    "dateFilename" => "Y-m-d", // Format de date pour le nom du fichier
    "dateLog" => "Y-m-d H:i:s.u" // Format de date pour le log en lui-même
  ],
  "fileExtension" => ".log" // Extension du fichier de log
];
 ```
**`logDir`**
 Chaîne de caractères selon votre choix. Si un slash est renseigné en fin de chaîne, il sera ignoré (_Ex: "/private/log", "/log", "/engine/error/log/", ..._)

**`formats["dateFilename"]`** Chaîne de caractères définissant le format de `DateTime` selon votre choix (_Ex: "Y-m-d", "Y", "d_h", ..._)

**`formats["dateLog"]`** Chaîne de caractères définissant la date du log enregistré (_Ex: "Y-m-d H:i:s", "His.u", \DateTime::RFC822, ..._)

**`fileExtension`** Chaîne de caractères utilisé pour nommer l'extension du fichier (_EX: ".log", ".txt", ".whatIwant", ..._)