# Installation
1. In the first place copy a file from `core/` to your project.
2. When you already copy files to your project you must include a `Router.php`
3. And now we must create an array of routes. For example:
```php
$routs = 
[
        [
		"uri" => "/{{temp}}",
		"handle" => function($temp)
			{
                           echo $temp;
			}
	]
        [
		"uri" => "/nice",
		"handle" => function()
			{
                           echo 'Hi';
			}
	]
];
```
* More about routes you can read [here.](https://github.com/monkov/php-router/wiki/Routes)
* {{temp}} - some value(Template for function). More about it you can read [here](https://github.com/monkov/php-router/wiki/Templates)
4. If you didn't want to install a router to root directory you could set base url of the router:
```php
$baseUrl = "/blog";
```
5. Finaly we must create an instance of the object `Router`:
```php
$router = new Router($routs, $baseUrl)
```
6. Good job! If you want to learn more about the router you can see other pages about it