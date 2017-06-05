PHP Models is a project to create an Active Record type ORM system.

## Usage

### Registering Tables

To make a table accessible in your code, as well as in your admin panel, go to the `models/models.php` file and insert your tables using the syntax below.

Open models.php and put your tables inside the models php file.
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
    protected $db = "database_name";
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
```
When `$create = true` you may start adding variables by `protected $column_name = 'data_type'`

When you add new variables, the table will be updated accordingly when the class is initialized.

So doing:
```php
class table_name1 extends Model{
    protected $create = true;
    
    protected $id = "id";
    protected $firstname = "varchar";
    protected $phonenumber = "int"; // changed from lastname = 'varchar'
```
Will rename the `lastname` column in the table to `phonenumber` and change the datatype from a `varchar` to an `int` 

Adding new variables will create new columns.

**NOTE: Currently there is not a way to delete columns by simply deleting variables, _yet_. That will be to come in future versions. Also that the only supported datatypes are int and varchar**

**NOTE: only changing the column name will initiate the alter query. In order to change the type, you must change the name as well. This will be patched in later versions**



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

// get one record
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

$table->save();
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