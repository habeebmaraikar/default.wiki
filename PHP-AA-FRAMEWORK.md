### Core Files of WebApp
- `<projectfolder>\core\`

### CoreApp - have all the CRUD Functions for SQL QUERY and few backend related functions
- `<projectfolder>\core\core.php`

### To Update Database Credentials and all other Constants of WebApp
- `<projectfolder>\core\define.php`

### Initialize the db connections , controllers and components of WebApp
- `<projectfolder>\core\init.php`

### Main file of WebApp Which includes all the files
- `<projectfolder>\core\App.php`

### PHP Routing Logic's
- `<projectfolder>\core\AppRoute.php`

### To Create Business Logic's and Components for WebApp
- `<projectfolder>\includes\controller\controller.php`
- `<projectfolder>\includes\components\components.php`

### Web APP Page Routing:
`<project folder>\includes\routes\Routes.php`

We have two functions to create a page in Frontend. 
-  App::createPage('home');
-  App::createTwigPage('first', $data=array());

### App::createPage('home')
- This function is for normal home.php file, in which we can do all the native PHP Development 

### App::createTwigPage('first', $data)
- This functions uses Twig as Template Engine. So first argument need to pass the `template name` and second argument is `array of data` to show in that page. We are using `(.html)` as a file extension for Twig Template. 

### Template Files
- `<projectfolder>\includes\views\`


In this framework, we can do the PHP development with MVC Architecture , PHP Routing etc.. 
and create pages using twig as template engine(.html) files or create a .php files as native php development.  


