This capability is inside the `miraframework\models` composer package found here: https://github.com/MiraFramework/models

## Usage

### Registering Tables

To make a table accessible in your code go to your apps model.php file inside `app_name/models/models.php` file and insert your tables using the syntax below.

### Existing Tables
```php
// models.php

// this syntax is used for already established tables
class table_name extends Model{}
```

You may specify the database in 1 of 2 ways.

Inside the class:

```php
// models.php

class table_name extends Model{
    public $db = "database_name";
}
```

or during instantiation:

```php
// routes.php

$model = new model("database_name");
```


### Maintaining Tables
```php
// this syntax is used for maintaining tables
class table_name extends Model{
    protected $create = true;
    
    protected $id = "id";
    protected $firstname = "varchar";
    protected $lastname = "varchar";

    public function create()
    {
        $this->column('id')->primaryKey();
        $this->column('firstname')->varchar()->length(250);
        $this->column('lastname')->varchar()->length(200);
        $this->column('foreign_key')->foreignKey('tableName.id')
             ->onDelete('Set Null')->onUpdate('Cascade');
    }
```
When a model has a create function, it will be called when the model is instantiated.

So doing:
```php
class table_name1 extends Model{
    protected $create = true;
    
    public function create()
    {
        $this->column('id')->primaryKey();
        $this->column('firstname')->varchar()->length(250);
        $this->column('lastnameOfUser')->varchar()->length(100); // changed name and length here
        $this->column('foreign_key')->foreignKey('tableName.id')
            ->onDelete('Set Null')->onUpdate('Cascade');
    }
```
Will rename the `lastname` column to `lastnameOfUser` and change the length to 100.

**NOTE: Currently there is not a way to delete columns by simply deleting variables, _yet_. That will be to come in future versions. Also that the only supported datatypes are `int`, `varchar`, `primary keys` and `foreign keys`**

## CRUD
Inside your working files:

### Create
```php
$table = new table_name("database_name");

$table->set_Firstname("value");
$table->set_Lastname("value");
$table->save();
```

### Read

```php
$table = new table_name("database_name");

// get all records
$table->all();

// get the first record
$table->get();

// get filtered records
$table->filter(" firstname = 'value' ");

// display the records
foreach($table->all() as $table){
    echo $table['column_name'];
}
```

### Update
```php
$table = new table_name("database_name");

$table->update_Firstname("john");
$table->update(" firstname = 'mike' "); // a where clause
```

### Delete
```php
$table = new table_name("database_name");

$table->delete(" firstname = 'mike' "); // where clause, deletes 1 record
$table->confirm(); // safety feature

$table->deleteAll(" firstname = 'mike' "); // where clause, deletes all record
$table->confirmAll(); // safety feature
```

## Foreign Keys

You can now access foreign keys through the ORM.

if you have a table called `leagues` which has a foreign key called `hosts` which links to `users`

```php
$model = new leagues();
$model->hosts()->filter(" id = '1' ")
```

This is an example where hosts is a foreign key to the users table