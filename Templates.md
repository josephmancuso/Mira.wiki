### Usage

Templates can be used in the `app/app_name/templates/` directory.

A route and template example might look like this:

```php
// inside Routes/route.pgp
Route::get("baseball/player/{id}/$", function(){
    $player = new player();
    $players = $player->filter(" id = '$id' ");

    Render::view("baseball.player-roster", [
        "players" => $player,
    ]);
});
```

then inside your template:

```php
// inside application/app/baseball/templates/player-roster.php

foreach ($_['players'] as $player) {
    echo $player['id'];
}
```

### Serving static files

Inside any template, there are a few helper functions to assist you in creating your app.

To serve a static file like a CSS or JS file, use `loadStatic("appname")`

`loadStatic()` returns a directory of the appname specified. 

### Example:

Inside any of your app templates:

```html
<link rel="stylesheet" href="<?=loadStatic('appname')?>/css/stylesheet.css">

<img src="<?=loadStatic('appname')?>/images/image1.png">
```