# Waring
If you want to understand this topic you should read [this.](https://github.com/monkov/php-router/wiki/Routes)
# What is the Templates?
### Templates - some variable which uses for passing parameters to the function.
Some code:
```php
$routs = [
     [
          "uri" => "/user/{{temp}}",
          "handle" => function($param) {
               echo "Hello, ".$temp;
          }
     ],
     [
          "uri" => "/user/new",
          "handle" => function() {
               echo "Create your own user";
          }
     ]

]
```
* {{temp}} - some dynamic variable. 

Static pages have a higher priority then dynamic pages:

For example: `www.example.com/user/Antony` output will be `Hello, Antony` 

But if open `www.example.com/user/new` output will be `Create your own user`
# Multi templates
```php
$routs = [
     [
          "uri" => "/user/{{temp}}/{{temp}}",
          "handle" => function($param) {
               echo "Hello, ".$temp[0].". ".$temp[1];
          }
     ]
]
```