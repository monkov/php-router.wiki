# Waring
If you want to understand this topic you should read [this.](https://github.com/monkov/php-router/wiki/Create-routs)
# What is the Templates?
### Templates - some variable which uses for passing parameters to the function.
Example. Firstly example of routs
```php
$routs = [
     [
          "uri" => "/blog/{{temp}}",
          "handle" => function($param) {
               echo $param;
          }
     ],
     [
          "uri" => "/blog/news",
          "handle" => function() {
               echo "News topic";
          }
     ]

]
```