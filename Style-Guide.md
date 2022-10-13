# Code Style
When working on Omni, follow these style guidelines. Failure to follow these will slow the process of merging changes.

## Whitespace
Use **tabs** instead of spaces for indentation and `\n` instead of CRLF line endings.

## Variables and Names
Use **let** instead of var. Use **const** where appropriate. Variables and function names must use **snake_case**.

Correct:
```JavaScript
let number_could_change = 20;
const number_stays_the_same = 10;
```

Incorrect:
```JavaScript
var numberCouldChange = 20;
var numberStaysTheSame = 10;
```

Use **descriptive names**. It is better for a name to be long than too short. Unnecessary shortening **harms code readability**. Never use names like `x` or `num`, these do not tell the reader anything about what the variable represents. The only exception to this is in canonical uses such as `i` in for loops.

## Strings
Use **double quotes** instead of single quotes. Use **string interpolation** with backticks where appropriate.

Correct:
```JavaScript
let my_string = "what's up";
let new_string = `Hey everyone, ${my_string}!`;
```

Incorrect:
```JavaScript
let my_string = 'what\'s up';
let new_string = 'Hey everyone, ' + my_string + '!';
```

## Brackets
Brackets should start on the same line as the name of whatever is being defined.

Correct:
```JavaScript
function my_function(some_parameter) {
//...
}
```

Incorrect:
```JavaScript
function my_function(some_parameter)
{
//...
}
```