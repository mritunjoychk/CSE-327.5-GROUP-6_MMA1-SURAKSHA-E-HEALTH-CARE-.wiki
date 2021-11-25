### # Coding Standards: (PHP)
### Naming Conventions:

### Variable Name:
PHP allows you to use dynamic variable names, called variable variables. You can name a variable with the value stored in another variable. That is, one variable contains the name of another variable.

For example, suppose you want to construct a variable named $city with the value Los Angeles. You can use the following statement:

$name_of_the_variable = "city";

$$name_of_the_variable - "Los Angeles";

$city = "Los Angeles";


### ### Constants Name:
A valid constant name starts with a letter or underscore (no $ sign before the constant name).

**Examples :**

define("GREETING", "........");

echo GREETING;

### ### Method Name:
A valid method name starts with a letter or underscore, followed by any number of letters, numbers, or underscores.

**Examples:**

function foo($arg_1, $arg_2, /* ..., */ $arg_n)

{

    echo "Example function.\n";

    return $retval;

}


######  Class Name:
A valid class name starts with a letter or underscore, followed by any number of letters, numbers, or underscores.

**Example:**

class SimpleClass

{
    
    public $var = 'a default value';

}

### ### Exception Name:
Because exceptions should be classes, the class naming convention applies here.

**Example:**

function checkNum($number) 
{

  if($number>1)
 
{

    throw new Exception("Value must be 1 or below");

  }

}

### I### ndentation and spacing:
Spacing and indentation should be consistent throughout code. Many developers choose to use 4-space or 2-space indentation. In PHP, each nested statement (e.g., a statement following a "{" brace) should be indented exactly once more than the previous line's indentation

**Example:**

function foo()
 {

  $x = 2;
  print($x);

}

function bar() 
{

  print(1);

}



