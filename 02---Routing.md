Routing is very easy in 'Undressed MVC'. It is done by matching a URL pattern with a callback method.

Inside the site/App/routes/routes.php file you'll see that there are already 2 defined routes.

## GET

```php

<?php 
/* Router class be found in site/Core/Router.class.php */

// pathToProject/
Router::get('','welcomeController@welcome');
/*
Will call the welcome() method inside 
site/App/Controllers/welcomeController.class.php
*/

// pathToProject/welcome
Router::get('welcome', 'welcomeController@welcome');
?>

```
These are two paths to the same method. These paths only work via GET.

### Passing parameters
In the following case you would to make that there is a class named pagesController inside a file named pagesController.class.php inside site/App/Controllers with a method (which is we call someMethod() but you can name whatever you'd like).

```php

Router::post('page/{id}', 'pagesController@someMethod');

```
Inside the pageController someMethod method you can access the 'id' parameter the following way

```php
<?php

Class pagesController
{

...

  public function someMethod() {
    if (isset($_REQUEST['id'])) {
      //Do whatever      
    }
  }

...

}

```


## POST

In order to work via POST it would need to call the post static method from the Router class

```php

// pathToProject/welcome
Router::post('welcome', 'welcomeController@someMethod');

```

## 404 - Not Found
If the path entered by the user is not defined in the routes.php file, the user will be directed to error_404() method in errorController class (site/App/Controllers/errorController.class.php)

```php

<?php

Class errorController
{
  
  public function error_404() {
    view('pages/404', array(

    ));

/*
If you'd like to not include the layout file (site/App/Views/_static/layout.view.php)
view_single('pages/404', array(

));
*/
  }
  
}

```
