Currently this framework supports several quick custom templating tags.

First create a file that ends with .engine.php

so: index.**engine.php**

```php
@if $variable @start
    {{ $variable }}
@elseif $anotherVariable @start
    {{ $variable }}
@else
    {{ $variable }}
@endif
```

is the equivalent to:

```php
<?php if ($variable) : ?>
    <?=$variable?>
<?php elseif ($anotherVariable) : ?>
    <?=$variable?>
<?php else : ?>
    <?=$variable?>
<?php endif; ?>
```

The currently supported template syntax are:

`@if`

`@elseif`

`@foreach`

`@for`

`@while`

`@endif`

`@endforeach`

`@endfor`

`@endwhile`

`@comment`

`@endcomment`

`@unless`

`@endunless`

`@use`

`@extends`


## More information

Only files ending in .engine.php will be converted into working code.

The framework will first look if a file named index.engine.php exists, then index.php after.

**NOTE: User input can also be converted, this must be escaped when inserting into database. Will update models and leave commit here when done**
