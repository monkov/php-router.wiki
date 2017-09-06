# Routes
Routes is a list of all the url that the router processes
# How to create routs
Here is a simple syntax:
```php
$routes = 
[
     [
          "uri" => "/",
	  "handle" => function() {
               echo "home page";
          }
     ]
]
```
* `uri` - part of the link after domain.

Example: `www.example.com/user/Anthony` where `/user/Anthony` is `uri`
* `handle` - function that executes on request
# You can also create [templates](https://github.com/monkov/php-router/wiki/Templates)
```php
$routes = 
[
     [
          "uri" => "/news/{{temp}}",
	  "handle" => function($temp) {
               echo "News about ".$temp;
          }
     ]
]
```