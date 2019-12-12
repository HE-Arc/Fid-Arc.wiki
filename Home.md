- [Cahier des charges](cahier-des-charges)
- [Planning](planning)
- [Maquettes](maquettes)
- [Guide utilisateur](user-guide)
- [Documentation endpoints API](API-endpoint-documentation)

***

# Documentation génération de doc

**Attention** : tous les commentaires doivent respecter le format [DocBlock ](https://docs.phpdoc.org/glossary.html#term-docblock)

- **Auto doc des routes et de l'api** : sous FidArc/public/docs (générée avec le package laravel-apidoc-generator)
  - installer package : <em>composer require mpociot/laravel-apidoc-generator</em>
  - puis lancer la générationd e doc avec : <em>php artisan api:generate</em>
- **Auto doc des classes, modèles, controllers...** : sous FidArc/generated_docs/build (générée avec le package sami)
  - récupérer le fichier [sami.phar](get.sensiolabs.org/sami.phar) et le mettre à la racine du projet
  - Ajouter un fichier sami.config.php à la racine également avec le contenu suivant ⬇️ 
```php
<?php
use Sami\Sami;
use Sami\RemoteRepository\GitHubRemoteRepository;
use Symfony\Component\Finder\Finder;

$iterator = Finder::create()
->files()
->name('*.php')
->exclude('node_modules')
->exclude('resources')
->exclude('database')
->exclude('config')
->exclude('routes')
->exclude('bootstrap')
->exclude('storage')
->exclude('vendor')
->in(__DIR__ .'/app');

return new Sami($iterator,[
'theme' => 'default',
'title' => 'My App',
'build_dir' => __DIR__ . '/generated_docs/build',
'cache_dir' => __DIR__ . '/generated_docs/cache',
]);
```
  - puis lancer la commande suivante : <em>php ./sami.phar update ./sami.config.php</em>