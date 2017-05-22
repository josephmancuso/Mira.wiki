Apps are designed to be complete containers. In other words, they are being designed to be drag and dropped into a project

### Creating an app

To create an app, create a folder with the app name into the `application/app/` directory

Inside that directory, create a `templates` directory as well as a `config.php` file.

### Config file

The config file is meant to create app specific header and footer templates

```php
// application/app/appname/config.php file

return [
    "header" => "appname.base",
    "footer" => "appname/footer"
];
```



