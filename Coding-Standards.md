# Overview
This section of the standard comprises what should be considered the standard coding elements that are required to ensure a high level of technical interoperability between shared PHP code.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119.

## Files
### General
- All PHP files ***MUST*** use the Unix LF (linefeed) line ending only.
- All PHP files ***MUST*** end with a non-blank line, terminated with a single LF.
- Use include_once if the file is being included conditionally.
- Use require_once if the file is being included unconditionally.
- The filename/path ***MUST NOT*** be surrounded by parenthesis when being included.
### Side Effects
- A file ***SHOULD*** declare new symbols (classes, functions, constants, etc.) and cause no other side effects, or it ***SHOULD*** execute logic with side effects, but ***SHOULD NOT*** do both.
    - The phrase "side effects" means execution of logic not directly related to declaring classes, functions, constants, etc., merely from including the file.
    - "Side effects" include but are not limited to: generating output, explicit use of require or include, connecting to external services, modifying ini settings, emitting errors or exceptions, modifying global or static variables, reading from or writing to a file, and so on.
### Naming
- Files ***MUST*** be named using whole words separated by an underscore.
- Files ***MUST*** be named only in lowercase.
- Directory structure ***MUST*** mirror the namespace structure including capitalization.
- Class files ***MUST*** be named class.classname.php
- Enums ***MUST*** be named enum.enumname.php
- Traits ***MUST*** be named trait.traitname.php

### PHP Tags
- PHP code ***MUST*** use the long `<?php ?>` tags or the short-echo `<?= ?>` tags; it ***MUST NOT*** use any other tag variations.
- The closing `?>` tag ***MUST*** be omitted from files containing only PHP.

### Namespace and Class Names
- Each class ***MUST*** be in a file by itself, and is in a namespace of at least one level.
- Class names ***MUST*** be declared in StudlyCaps.
- Classes ***MUST*** use formal namespaces.

#### classes/Application/class.usermanagement.php
```php 
<?php
namespace Application;
class UserManagement
{
    public function __construct()
    {
        // Method body goes here.
    }
}
```

## Classes
### General
- The term "class" refers to all classes, interfaces, and traits.
- Any closing brace ***MUST NOT*** be followed by any comment or statement on the same line.
- When instantiating a new class, parentheses ***MUST*** always be present even when there are no arguments passed to the constructor.
- Classes ***SHOULD*** be declared as final. Where this is not possible, methods ***MUST*** be declared as final.
- When present, the abstract and final declarations ***MUST*** precede the visibility declaration

### Extends and Implements
- The extends and implements keywords ***MUST*** be declared on the same line as the class name.
- The opening brace for the class ***MUST*** go on its own line; the closing brace for the class ***MUST*** go on the next line after the body.
- Opening braces ***MUST*** be on their own line and ***MUST NOT*** be preceded or followed by a blank line.
- Closing braces ***MUST*** be on their own line and ***MUST NOT*** be preceded by a blank line.

### Using Traits
- The `use` keyword used inside the classes to implement traits ***MUST*** be declared on the next line after the opening brace.
- Each individual trait that is imported into a class ***MUST*** be included one-per-line and each inclusion ***MUST*** have its own `use` import statement.
- When the class has nothing after the `use` import statement, the class closing brace ***MUST*** be on the next line after the `use` import statement.
- When using the `insteadof` and `as` operators they must be used as follows taking note of indentation, spacing, and new lines.
```php
class Talker
{
    use A;
    use B {
        A::smallTalk insteadof B;
    }
    use C {
        B::bigTalk insteadof C;
        C::mediumTalk as FooBar;
    }
}
```
## Constants
- Class constants ***MUST*** be declared in all upper case with underscore separators.
- Visibility ***MUST*** be declared on all constants.

## Properties
- Properties ***MUST*** be declared in snake_case format.
- Visibility ***MUST*** be declared on all properties.
- Properties ***MUST*** either be private or public.
- The var keyword ***MUST NOT*** be used to declare a property.
- There ***MUST NOT*** be more than one property declared per statement.
- Property names ***MUST NOT*** be prefixed with a single underscore to indicate protected or private visibility. That is, an underscore prefix explicitly has no meaning.
- There ***MUST*** be a space between type declaration and property name.
- Properties ***MUST*** be declared before methods.
- Properties that are set using values passed via the constructor ***MAY*** be defined in the constructor argument list.
- Properties ***SHOULD*** be grouped by type and visibility with public listed first.

## Methods and Functions
- Method names ***MUST*** be declared in camelCase().
- Visibility ***MUST*** be declared on all methods.
- Declare public methods first, then private methods.
- The constructor ***MUST*** always be declared first.
- Method names ***MUST NOT*** be prefixed with a single underscore to indicate protected or private visibility. That is, an underscore prefix explicitly has no meaning
- Method and function names ***MUST NOT*** be declared with space after the method name. The opening brace ***MUST*** go on its own line, and the closing brace ***MUST*** go on the next line following the body. There ***MUST NOT*** be a space after the opening parenthesis, and there ***MUST NOT*** be a space before the closing parenthesis.
- When present, the static declaration ***MUST*** come after the visibility declaration.

## Method and Function Arguments
- In the argument list, there ***MUST NOT*** be a space before each comma, and there ***MUST*** be one space after each comma.
- Method and function arguments with default values ***MUST*** go at the end of the argument list.
- Argument lists ***MAY*** be split across multiple lines, where each subsequent line is indented once. When doing so, the first item in the list ***MUST*** be on the next line, and there ***MUST*** be only one argument per line.
- When the argument list is split across multiple lines, the closing parenthesis and opening brace ***MUST*** be placed together on their own line with one space between them.
- When the argument list is split across multiple lines, there ***SHOULD*** be a trailing comma following the last argument.
- All arguments ***MUST*** have a type hint.
- A return type ***MUST*** be specified. There ***MUST*** be one space after the colon followed by the type declaration. The colon and declaration ***MUST*** be on the same line as the argument list closing parenthesis with no spaces between the two characters
- In nullable type declarations, there ***MUST NOT*** be a space between the question mark and the type.
- When using the reference operator `&` before an argument, there ***MUST NOT*** be a space after it.
- There ***MUST NOT*** be a space between the variadic three dot operator (`...`) and the argument name.
- When combining both the reference operator (`&`) and the variadic three dot operator (`...`), there ***MUST NOT*** be any space between the two of them.

## Method and Function Return Values
- Functions and methods ***SHOULD*** only have a single return value type. The exception is to allow `null` or `false` as a return value.
- There ***MUST*** be a lank line before return statements

## Method and Function Calls
- When making a method or function call:
  - there ***MUST NOT*** be a space between the method or function name and the opening parenthesis
  - there ***MUST NOT*** be a space after the opening parenthesis
  - there ***MUST NOT*** be a space before the closing parenthesis. 
- In the argument list, there ***MUST NOT*** be a space before each comma, and there ***MUST*** be one space after each comma.
- Argument lists ***MAY*** be split across multiple lines, where each subsequent line is indented once. When doing so, the first item in the list ***MUST*** be on the next line, and there ***MUST*** be only one argument per line. A single argument being split across multiple lines (as might be the case with an anonymous function or array) does not constitute splitting the argument list itself.

## Lines
- Lines ***SHOULD*** be less than 240 characters in length.
- Lines longer than 180 characters in length ***SHOULD*** be split into multiple subsequent lines of no more than 160 characters each.
- There ***MUST NOT*** be trailing whitespace at the end of lines.
- Blank lines ***SHOULD*** be added to improve readability and to indicate related blocks of code except where explicitly forbidden.
- There ***MUST NOT*** be more than one statement per line.
- Code ***MUST*** use an indent of 4 spaces for each indent level, and ***MUST NOT*** use tabs for indenting.

## Keywords and Types
- All PHP reserved keywords and types ***MUST*** be in lower case.
- Any new types and keywords added to future PHP versions ***MUST*** be in lower case.
- Short form of type keywords ***MUST*** be used i.e. `bool` instead of boolean, `int` instead of integer etc.

## Declare Statements, Namespace, and Import Statements
- The header of a PHP file may consist of a number of different blocks. If present, each of the blocks below ***MUST*** be separated by a single blank line, and ***MUST NOT*** contain a blank line. Each block ***MUST*** be in the order listed below, although blocks that are not relevant may be omitted.
  1. Opening `<?php` tag.
  2. One or more `declare` statements.
  3. The `namespace` declaration of the file.
  4. One or more class-based `use` import statements.
  5. One or more function-based `use` import statements.
  6. One or more constant-based `use` import statements.
  7. The remainder of the code in the file.
- When a file contains a mix of HTML and PHP, any of the above sections may still be used. If so, they ***MUST*** be present at the top of the file, even if the remainder of the code consists of a closing PHP tag and then a mixture of HTML and PHP.
- When the opening <?php tag is on the first line of the file, it ***MUST*** be on its own line with no other statements unless it is a file containing markup outside of PHP opening and closing tags.
- Import statements ***MUST*** never begin with a leading backslash as they must always be fully qualified.
- Class imports ***SHOULD NOT*** be aliased unless it is necessary to resolve a conflict.
- Imports ***SHOULD*** be sorted alphabetically.
- Compound namespaces with a depth of more than two ***MUST NOT*** be used
- When wishing to declare strict types in files containing markup outside PHP opening and closing tags, the declaration ***MUST*** be on the first line of the file and include an opening PHP tag, the strict types declaration and closing tag.
- Declare statements ***MUST*** contain no spaces and ***MUST*** be exactly declare(strict_types=1) (with an optional semi-colon terminator).

## Control Structures
- There ***MUST*** be one space after the control structure keyword
- There ***MUST NOT*** be a space after the opening parenthesis
- There ***MUST NOT*** be a space before the closing parenthesis
- There ***MUST*** be one space between the closing parenthesis and the opening brace
- The structure body ***MUST*** be indented once
- The body ***MUST*** be on the next line after the opening brace
- The closing brace ***MUST*** be on the next line after the body
- The body of each structure ***MUST*** be enclosed by braces. This standardizes how the structures look and reduces the likelihood of introducing errors as new lines get added to the body.
- Always use identical comparison.

## Control Structures - `if`, `elseif`, `else`
- There ***MUST*** be a space before and after the parenthesis surrounding the condition.
- The opening brace ***MUST*** be on the same line as the condidtion.
- The closing brace ***MUST*** be on the line following the body
- The final closing brace ***MUST*** be on a line by itself.
- The keyword `elseif` ***MUST*** be used instead of `else if` so that all control keywords look like single words.
- Expressions in parentheses ***MAY*** be split across multiple lines, where each subsequent line is indented at least once. When doing so, the first condition ***MUST*** be on the next line. The closing parenthesis and opening brace ***MUST*** be placed together on their own line with one space between them. Boolean operators between conditions ***MUST*** always be at the beginning of the line.

## Control Structures - `switch`, `case`
- The `case` statement ***MUST*** be indented one level past the `switch` statement.
- The `break` keyword ***MUST*** be indented to the same level as the case body.
- There ***MUST*** be a comment such as // no break when fall-through is intentional in a non-empty case body.
- Expressions in parentheses ***MAY*** be split across multiple lines, where each subsequent line is indented at least once. When doing so, the first condition ***MUST*** be on the next line. The closing parenthesis and opening brace ***MUST*** be placed together on their own line with one space between them. Boolean operators between conditions ***MUST*** always be at the beginning of the line.

## Control Structures - `while`, `do-while`
- A `while` statement is structured with the same rules as an `if` statement.
- A `do while` statement is structured with the keyword `do` followed by a space and the opening braces on the first line. The body is indented one level. The end of the loop consists of the closing brace, a space, the `while` keyword, a space, and the condition ending with a semicolon.
- Expressions in parentheses ***MAY*** be split across multiple lines, where each subsequent line is indented at least once. When doing so, the first condition ***MUST*** be on the next line. The closing parenthesis and opening brace ***MUST*** be placed together on their own line with one space between them. Boolean operators between conditions ***MUST*** always be at the beginning of the line.

## Control Structures - `for`
- A `for` statement is structured with the `for` keyword, followed by the start/end condition/step in parenthesis, and the opening brace on a single line. The body is indented a single level. The closing brace is on a line by itself.
- Expressions in parentheses ***MAY*** be split across multiple lines, where each subsequent line is indented at least once. When doing so, the first condition ***MUST*** be on the next line. The closing parenthesis and opening brace ***MUST*** be placed together on their own line with one space between them. Boolean operators between conditions ***MUST*** always be at the beginning of the line.

## Control Structures - `foreach`
- A `foreach` statement is structured with the `foreach` keyword followed by the iteration definition in parenthesis as such: `$iterator as $key => $value`. The opening brace ends that line. The body of the structure is indented one level. The structure ends with a closing brace on a line by itself.
- If the `$key` variable is not used within the structure, it ***MUST*** not be included in the definition.

## Control Structures - `try`, `catch`, `finally`
- A try-catch-finally block looks like the following. Note the placement of parentheses, spaces, and braces.
```php
try {
    // try body
} catch (FirstThrowableType $e) {
    // catch body
} catch (OtherThrowableType | AnotherThrowableType $e) {
    // catch body
} finally {
    // finally body
}
```

## Operators
### Unary
- The increment/decrement operators ***MUST NOT*** have any space between the operator and operand.
- The not operator (`!`) ***MUST NOT*** be used.
### Type casting
- Type casting operators ***MUST NOT*** have any space within the parentheses
### Binary
- All binary arithmetic, comparison, assignment, bitwise, logical, string, and type operators ***MUST*** be preceded and followed by at least one space
### Ternary
- The conditional operator, also known simply as the ternary operator, ***MUST*** be preceded and followed by at least one space around both the ? and : characters.
- When the middle operand of the conditional operator is omitted, the operator ***MUST*** follow the same style rules as other binary comparison operators.

## Closures and Anonymous Classes
- Closures ***MUST*** be declared with a space after the function keyword, and a space before and after the use keyword.
- The opening brace ***MUST*** go on the same line, and the closing brace ***MUST*** go on the next line following the body.
- There ***MUST NOT*** be a space after the opening parenthesis of the argument list or variable list, and there ***MUST NOT*** be a space before the closing parenthesis of the argument list or variable list.
- In the argument list and variable list, there ***MUST NOT*** be a space before each comma, and there ***MUST*** be one space after each comma.
- Closure arguments with default values ***MUST*** go at the end of the argument list.
- If a return type is present, it ***MUST*** follow the same rules as with normal functions and methods; if the use keyword is present, the colon ***MUST*** follow the use list closing parentheses with no spaces between the two characters.
- Argument lists and variable lists ***MAY*** be split across multiple lines, where each subsequent line is indented once. When doing so, the first item in the list ***MUST*** be on the next line, and there ***MUST*** be only one argument or variable per line.
- When the ending list (whether of arguments or variables) is split across multiple lines, the closing parenthesis and opening brace ***MUST*** be placed together on their own line with one space between them.
- The formatting rules also apply when the closure is used directly in a function or method call as an argument.

## Strings
- Single quotes ***MUST*** be used.
- Use concatenation when variables are included in the string.
- The single dot ***MUST*** be used to concatenate strings.
- There ***MUST*** be a space on either side of the concatenation operator.
- Long strings ***SHOULD*** be broken up using the concatenation operator at the end of each line.
- Strings ***SHOULD NOT*** be designed to be concatenated in the UI. Every string ***SHOULD*** stand on its own. This will help with any language issues in the future.
- Strings ***MUST NOT*** begin or end with whitespace.

## Forbidden variables, constants, functions
- `__NAMESPACE__`
- `eval`
- backticks (`` ` ``)
- `goto`
- `preg_replace()` with /e modifier

## Discouraged variables, constants, functions
- Magic methods (There ***MUST*** be an explanation/rationale given if used)

## Arrays
- Short array syntax ***MUST*** be used.
- When being declared with multiple values, arrays ***MUST*** be declared in multiline format.
- The final item in the array ***MUST*** have a trailing comma after it.
- Each line in a multiline array declaration ***MUST*** be indented a single level.
- The first line in a multiline array declaration ***MUST*** end with the opening bracket.
- The closing bracket ***MUST*** be on a line by itself and indented to the same level as the variable.
##### Example of proper formatting:
```php 
$multiLevelArray = [
    1 => 999,
    'two' => 42,
    'details' => [
        'red',
        'round',
    ],
];
$singleValue = ['value'];
$singleValueWithKey = [ 1 => 'value'];
```

## Comments
- Inline comments ***MUST*** begin with two slashes //.
- The first line of a comment ***MUST*** begin with a digit or capital letter.
- A comment ***MUST*** end with proper punctuation.
- TODO statements ***SHOULD*** be resolved before the code can be released to production. If there is a reason the TODO should remain, a ticket ***MUST*** be created for the TODO item and the ticket number ***MUST*** replace the TODO description.

## Documentation Blocks
### Property
- ***MAY*** use if a description of the property is required.
### Method and Function
- ***MAY*** include a short description of the function’s purpose.
- The @param tag ***MUST*** be included ***only*** in either of the two conditions:
  1. An explanation of the parameter is required to understand the purpose of the parameter (though this ***SHOULD*** be able to be avoided by proper naming)
  2. Type hinting is not available for the parameter.
- The @return tag ***MUST*** be included ***only*** if a return type hint is ***NOT*** available. Otherwise, it ***SHOULD NOT*** be included.
- The @throws tag ***MUST*** be included if an error can be thrown in the operation of the method or function.

## Attributes
- Attributes can provide useful information regarding how a method or function works. Use them where possible. As long as there is no need for compatability with previous versions of PHP, attributes can be multiline.
- Introduced in PHP 8.0, more information can be found [here](https://www.php.net/manual/en/language.attributes.overview.php).

## Overview
#### Example A
```php 
<?php
declare(strict_types=1);

namespace General;

use JetBrains\PhpStorm\ArrayShape;
use JetBrains\PhpStorm\Pure;

use function round;

/**
 * Takes a given amount and returns a formatted string based on the currency type.
 */
final class Currency extends CurrencyData
{
    public static function format(CurrencyEnum $currency, float $amount): string
    {
        $details = self::getDetails($currency);
        
        return $details['code'] . ' ' . round($amount, 2);
    }
    
    public static function formatHTML(?CurrencyEnum $currency, float $amount): string
    {
        if ($currency === null) {
            $currency = CurrencyEnum::default();
        }
        
        $details = self::getDetails($currency);
        
        return $details['symbol'] . ' ' . round($amount, 2) . ' ' . $details['code'];
    }
    
    #[Pure]
    #[ArrayShape([
        'code' ='string',
        'countryname' ='string',
        'name' ='string',
        'symbol' ='string',
    ])]
    public static function getDetails(CurrencyEnum $currency): array
    {
        $data = self::data();
        return $data[$currency->value];
    }
}
```
