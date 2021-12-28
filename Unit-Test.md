### **Unit Test — Unit testing framework**
PHPUnit
## **Overview:** 
PHPUnit is a testing framework designed for programmers. It's part of the xUnit architecture for unit testing frameworks, which started with SUnit and grew in popularity with JUnit. Sebastian Bergmann designed PHPUnit, and its development is maintained on GitHub. This is a fantastic testing framework for developing PHP web application unit tests. We can direct test-driven enhancement with the aid of PHPUnit.
## **Fixtures:**
Building the code to put the world up in a known state and then restore it to its original state when the test is over is one of the most time-consuming portions of writing tests. The fixture of the test refers to this known condition.
The fixture for testing array operations with PHPUnit was the array saved in the $stack variable. The fixture will almost always be more sophisticated than a basic array, and the amount of code required to set it up will increase proportionately. The noise of setting up the fixtures drowns out the real content of the exam. When you create numerous tests with comparable fixtures, the situation becomes even worse. We would have to replicate the code that sets up the fixture for each test we write if the testing framework didn't assist us out.
## **Writing tests:**
  1. A class's tests are stored in a class.
1.   The class test (most of the time) derives from phpunit.
1.   The tests are designated test* and are public methods.
1.  You can also mark a method as a test method by adding the @test annotation to its docblock.
1.   Assertion methods such as asserName are used within the test methods to ensure that an actual value matches an anticipated value.
## Example: 
Testing array operations with PHPUnit.
```php
<?php declare(strict_types=1);
use PHPUnit\Framework\TestCase;

final class StackTest extends TestCase
{
    public function testPushAndPop(): void
    {
        $stack = [];
        $this->assertSame(0, count($stack));

        array_push($stack, 'foo');
        $this->assertSame('foo', $stack[count($stack)-1]);
        $this->assertSame(1, count($stack));

        $this->assertSame('foo', array_pop($stack));
        $this->assertSame(0, count($stack));
    }
}
```
## **Test Dependencies:**
Declarating explicit dependencies between test methods is supported by PHPUnit. These dependencies don't specify the order in which the test methods should be run, but they do allow a producer to return an instance of the test fixture and send it to the dependent consumers.
## **Example:**
This example below shows how to use the @depends annotation to express dependencies between test methods.
```php
<?php declare(strict_types=1);
use PHPUnit\Framework\TestCase;
			
final class StackTest extends TestCase
{
    public function testEmpty(): array
    {
        $stack = [];
        $this->assertEmpty($stack);

        return $stack;
    }

    /**
     * @depends testEmpty
     */
    public function testPush(array $stack): array
    {
        array_push($stack, 'foo');
        $this->assertSame('foo', $stack[count($stack)-1]);
        $this->assertNotEmpty($stack);

        return $stack;
    }

    /**
     * @depends testPush
     */
    public function testPop(array $stack): void
    {
        $this->assertSame('foo', array_pop($stack));
        $this->assertEmpty($stack);
    }
}
```
 ## **Test suite:**
Different approaches of structuring tests and combining them into a test suite are supported by PHPUnit. Keeping all test case source files under a test directory is the simplest method to create a test suite. By recursively scanning the test directory, PHPUnit can automatically locate and run the tests.
## **The Command-Line Test Runner:**
The phpunit command may be used to start the PHPUnit command-line test runner. The following code demonstrates how to use the PHPUnit command-line test runner to execute tests: 
phpunit ArrayTest
PHPUnit 6.5.0 by Sebastian Bergmann and contributors.

..

Time: 0 seconds


OK (2 tests, 2 assertions)
The PHPUnit command-line test runner will seek for an ArrayTest.php sourcefile in the current working directory, load it, and expect to find an ArrayTest test case class if it is executed as indicated above. The tests for that class will then be run.

