### # Coding Standards: (PHP)
### Naming Conventions:

### Variable Name:
PHP allows you to use dynamic variable names, called variable variables. You may give a variable a name based on the value of another variable. In other words, one variable holds the name of another.
For example, suppose you want to construct a variable named $city with the value Dhaka. You can use the following statement:

$name_of_the_variable = "city";

$$name_of_the_variable - "Dhaka";

$city = "Dhaka";


### ### Constants Name:
The name of a valid constant must begin with a letter or an underscore.(no $ sign before the constant name).

**Examples :**

define("GREETING", "........");

echo GREETING;

### ### Method Name:
Any amount of letters, numerals, or underscores can follow a letter or underscore in a valid method name.
**Examples:**

function foo($arg_1, $arg_2, /* ..., */ $arg_n)

{

    echo "Example function.\n";

    return $retval;

}


######  Class Name:
Any number of letters, digits, or underscores can follow a letter or underscore in a valid class name.
**Example:**

class SimpleClass

{
    
    public $var = 'a default value';

}

### ### Exception Name:
Because exceptions should be treated as classes, the naming standard for classes applies.
**Example:**

function checkNum($number) 
{

  if($number>1)
 
{

    throw new Exception("Value must be 1 or below");

  }

}

###### Indentation and spacing:
Indentation and spacing should be constant throughout the code. Many programmers prefer a 4-space or 2-space indentation. Each layered statement in PHP is called a nested statement. (e.g., a statement following a "{" brace) should be indented exactly once more than the previous line's indentation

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



