# Introduction to JavaScript

## Objectives
* Introduce the 5 primitive data types
* Work with numbers and numeric operators
* Work with strings and common string methods

## The 5 primitive data types
* Numbers
```JavaScript
4
9.3
-10

// We can do some math
4 + 10  // 14
1/5     // 0.2

// Modulo - remainder operator
10 % 3    // 1
24 % 2    // 0
15 % 11   // 4
```
* Strings
```JavaScript
// Single or double quotes OK
"Hello World"
'Hello World'
"43"

// Concatenation
"charlie" + "brown"  // "charliebrown"

// Escape characters start with "\"
"Singin \"Do wah diddy, diddy, dum diddy do\""
"This is a backslash: \\"

// Strings have a length property
"hello world".length   // 11

"Access individual characters using [] and an index"
"hello"[0]    // "h"
"hello"[4]    // "o" 
```

* **Quick exercises**: evaluate the following statements
```JavaScript
// 1.
100 % 3

// 2.
("blah" + "blah")[6]

// 3.
"hello".length % "hi\\".length
```

* Booleans
```JavaScript
true
false
```
* Null: representation of no value
```JavaScript
null
```
* Undefined: variable declared but not initialized
```JavaScript
undefined
null === undefined // false
null == undefined // true
null === null // true
```

## Builtin methods
* `alert`
* `prompt`
* `console.log`
