##### Reference
* Script File Structure
* Identifier Reference
* Operator Reference
* Flag Reference
* Keyword Reference
* Statement Reference
* Expression Reference
* Cast Reference
##### Methods
* Function Reference
* Events Reference
* State Reference
##### Values
* Variable Reference
* Property Reference
* Group Reference
* Struct Reference
* Array Reference
* Literals Reference
* Default Value Reference
##### Conventions
* Language Reference Notation
* Papyrus Naming Conventions


# Statement Reference
* https://www.creationkit.com/fallout4/index.php?title=Statement_Reference
A statement is an arrangement of [[Expression Reference|expressions]] used to perform work (and may just be a simple expression).
There are also some more complicated statements like "if" and "while".

## Define Statement
```
<define statement> ::= <type> <identifier> ['=' <expression>]
```

A define statement defines a single [[Variable Reference|variable]] and, optionally, initializes it to a value.
If a value is not given to it, it starts with the standard [[Default Value Reference|default value]].
A variable defined inside a function does not conflict with a variable defined in another function.
A variable defined in an if or while block will not conflict with a variable defined in another if or while block that is not a child or a parent of the block that defined it.

### Examples
```papyrus
; Create an integer variable named var that starts with the default value of 0
int var
```
```papyrus
; Create a float variable name seconds that starts with a default value
float seconds = CurrentTimeInMinutes() * 60.0f
```

## Assign Statement
```
<assign statement> ::= (<l-value> '=' <expression>) |
                       (<l-value> '+=' <expression>) |
                       (<l-value> '-=' <expression>) |
                       (<l-value> '*=' <expression>) |
                       (<l-value> '/=' <expression>) |
                       (<l-value> '%=' <expression>)
<l-value>          ::= ([<expression> '.'] <identifier>)
                       (<expression> '[' <expression> ']')
```
An assignment statement calculates the results of the expression to the left of the assignment operator, and variable referred to by the l-value,
and either assigns the result to the l-value, or modifies the l-value by the result.

### Examples
```papyrus
; Assign 5 to x
x = 5
```
```papyrus
; Increment the property by the calculated value
MyObject.MyProperty += CoolFunction() * 10
```

## Return Statement
```
'Return' [<expression>]
```
The return statement immediately stops running the function, calculates the result of the expression (if it exists), and returns it to the caller.
The type the expression resolves to must match the return type of the function.
If the function has no return type, then just use a return statement with no expression.
If a function with a return type exits without a return statement, then None will be return (and a warning printed by the game if None is not allowed to be assigned to the return type)

### Examples
```papyrus
; Assuming the return type is int, return the value to the caller
Return 5
```
```papyrus
; Return immediately, returning nothing
Return
x = 5 ; This never runs, because execution has exited this function
```

## If Statement
```
<if statement> ::= 'if' <expression>
                     <statement>*
                   ['elseif' <expression>
                     <statement>*]*
                   ['else'
                     <statement>*]
                   'endIf'
```

The if statement calculates its expression and, if the result is true, runs the statements underneath it until it runs into
an "elseif", "else", or "endif". If the expression's result is false, then it jumps down the if, checking each "elseif" as well until
it hits an "else" (which then runs its statements) or an "endif". At each "elseif" encountered, it will check the expression and, if true,
run the statements under it and if false, will jump to the next "elseif", "else", or "endIf".

### Examples
```papyrus
; If value is true, will set x to 1, otherwise it will do nothing
if value
  x = 1
endIf
```
```papyrus
; If myCoolValue is 20, will set x to 5, otherwise it will set it to 10
if myCoolValue == 20
  x = 5
else
  x = 10
endIf
```
```papyrus
; If the value is above 10 it will set x to 1, if it is below 10 it will set x to -1, otherwise it will set x to 0
if value > 10
  x = 1
elseif value < 10
  x = -1
else
  x = 0
endIf
```

## While Statement
```
'while' <expression>
	<statement>*
'endWhile'
```
The while statement is a loop and will repeatedly execute the statements inside it until the expression is false.

### Examples
```papyrus
; Loop until x is 10
x = 0
while x < 10
	DoCoolStuff()
	x += 1
endWhile
```


# Struct Reference
* https://www.creationkit.com/fallout4/index.php?title=Struct_Reference
Structs are basically mini-objects that can hold several variables of different types, but cannot contain functions or events, and cannot extend any objects or other structs.
However, like objects (and unlike structs in other languages) they are passed and held onto by reference, not by value. Structs may be used in arrays.

## Defining a Struct
```
<struct> ::= 'struct' <identifier>
             <variable definition>+
             'endstruct'
```
A struct is defined by having its name on the line with the struct, followed by the list of variables the struct contains, and terminated with 'endStruct'.
The variables inside a struct can be anything except another struct, an array, or a var. Struct variables also may not be defined as const.
Unlike object variables, struct variables may have documentation strings attached.

### Examples
```papyrus
; A struct containing two floats
struct Point
  float X
  float Y
endStruct
```
```papyrus
; A struct containing a quest and a stage to set
struct QuestStage
  Quest QuestToSet
  {The quest whose stage is to be set}
  int StageToSet
  {The stage to set on the quest}
endStruct
```
```papyrus
; A struct that will FAIL to compile
struct BadStruct
  Var MyVariable ; BAD - cannot contain var type variables
  int[] MyArray ; BAD - cannot contain arrays
  Point MyPoint ; BAD - cannot contain other structs
  float MyFloat const ; BAD - cannot have const variables
endStruct
```

## Struct Creation
```
<struct creation> ::= 'new' <struct type>
```
To create a struct, use the "new" keyword, followed by the type.
The initial value of each variable in the struct will be the default value specified for each member in the struct definition.

If you make a struct property, then the Creation Kit will create and set up the struct for you if the CK user gives it a value.
Note that this cannot appear in the script outside of a function.

### Examples
```papyrus
; Create a new point structure.
Point myPoint = new Point
```
```papyrus
; Create an array of five new point structures.
Point[] array = new Point[5]
array[0] = new Point
array[1] = new Point
array[2] = new Point
array[3] = new Point
array[4] = new Point
```

## Accessing Struct Types in Other Scripts
```
<struct type> ::= <script name> ':' <struct name>
```
You can access a struct type defined in another script by prefixing the name of the struct with the name of the script containing the struct, separating them with a colon.
If you don't want to type in the script name all the type, you can use [[Script File Structure#Imports|Import]], just like with global functions.

### Examples
```papyrus
; Assume Point struct is defined in MyScript
MyScript:Point myPoint = new MyScript:Point
```

## Struct Members
```
<struct access> ::= <expression> '.' <member name>
```
To get a specific struct member, put its name after a dot, just like accessing a property on a script.

### Examples
```papyrus
; get X element of a point
x = myPoint.X
```
```papyrus
; Set the quest stage contained in the "questStage" struct defined above
myQuestStage.QuestToSet.SetStage(myQuestStage.StageToSet)
```


# Variable Reference
* https://www.creationkit.com/fallout4/index.php?title=Variable_Reference
A variable is storage for a single value in Papyrus. Depending on its type, it may be a value or a reference to a value.
Variables may be defined in the [[Script File Structure|script]], or inside a specific [[Function Reference|function]] or block.

## Defining Variables
* In script: `<variable definition> ::= <type> <identifier> ['=' <constant>] (<flags>)*`
* In struct: `<variable definition> ::= <type> <identifier> ['=' <constant>] (<flags>)* (<terminator> <docstring>)?`
* In function: `<variable definition> ::= <type> <identifier> ['=' <expression>]`

Variables are defined simply by writing the type, followed by the [[Identifier Reference|identifier]] to use for the variable.

You may optionally follow the variable with an equals sign and an expression (in a function) or value (in a script) to initialize the variable with that value on the same line.
If you do not give it an initial value, then it will start with a [[Default Value Reference|default value]].

Variables in scripts do not have to be defined before use, but variables inside functions do. Variables defined in scripts may have [[Flag Reference|flags]].

The identifier must be unique within the block it is defined.
In other words, if your script has a variable named "foo", then none of the functions may have a local variable named "foo" defined in them.
However, if one function has a variable named "foo", then a different function in the same script can also have a "foo" variable.

Variables defined inside a block (like an "if" or "while") are local to that block.

Non-const variables may not be defined in native or const scripts (though they can be defined inside functions in these scripts)

Only variable definitions in structs may have documentation strings.

### Examples
```papyrus
; Defines a variable named "foo" that is an integer
int foo
```
```papyrus
; Defines a variable named "bar" that starts with a value of 10.5 times x (must be in a function)
float bar = 10.5 * x
```
```papyrus
; Defines to variables, both named foo, that are distinct
if x
  int foo = 10
else
  float foo = 10.5
endIf
; Can't access foo out here!
foo = 10 ; fails to compile!
```

## Value Variables
Variables that are of type int, float, bool, or string are referred to as "value variables".
These variables simply store a value, and when you assign them to each other, or pass them off to a function, they copy their value.

### Examples
```papyrus
x = 5
y = x ; Copies the value of x and puts it into y
y = 6 ; Changes the value of y to 6, but doesn't touch x, which is still 5
```

## Reference Values
Variables that are objects, arrays, or structs are referred to as "reference variables".
These variables point at a value instead of storing it, so if you assign one variable to another, both point at the same value and changes made to one will reflect in the other.

### Examples
```papyrus
x = MyObject
x.SetCoolValue(5) ; Sets the cool value of the object pointed to by x to 5
y = x ; Y now also points at MyObject
y.SetCoolValue(10) ; Sets the cool value of the object pointed to by both x and y to 10
a = x.GetCoolValue() ; Returns 10!
b = y.GetCoolValue() ; Also returns 10!
```

## Var Variables
Variables of type "var" can hold any value, and remember the type of the object they are holding.
You can't do anything with a var variable except ask it what type it is or cast it to a type.

### Examples
```papyrus
var x = 1 ; x is now an int and contains 1
x = 1.5 ; x is now a float and contains 1.5
x = "Hello World" ; x is now a string and contains "Hello World"
x = akActivator ; x is now whatever akActivator is and contains it

if x is int
  Debug.Trace("x is an integer: " + x as Int)
elseIf x is float
  Debug.Trace("x is a float: " + x as Float)
endIf
```


# Script File Structure
* https://www.creationkit.com/fallout4/index.php?title=Script_File_Structure

```
<header line>
(<import>|<variable definition>|<struct definition>|<custom event definition>|<property definition>|<group definition>|<state definition>|
 <function definition>|<event definition>)*
```
A Papyrus script is a text file with the extension ".psc" that consists of a header line at the beginning of the file, followed by
a collection of imports, [[Variable Reference|variables]], [[Struct Reference|structs]], [[Property Reference|properties]],
[[Group Reference|groups]], [[State Reference|states]], [[Function Reference|functions]], [[Events Reference|events]], and
[[Events Reference#Creating a Custom Event|custom event definitions]].
The order of these elements is not important as long as the header line is the first non-comment line in the file.

## Header Line
```
<Header Line> ::= 'ScriptName' <identifier> ['extends' <identifier>] ['Native'] (<flags>)*
```

The header line of the script consists of the [[Keyword Reference|keyword]] "ScriptName" followed by the [[Identifier Reference|identifier]] of the script (which must match the name of the file).

If the script extends another script, then the name of the script is followed by the "Extends" [[Keyword Reference|keyword]] and the name of the script it extends.
And finally, by any [[Flag Reference|flags]].

Scripts can be specified as 'native' by adding the "Native" keyword to the scriptname line.
This signals that the object is defined as a native object in game, allows the script to define new events, define native functions, and does not allow it to contain any variables or auto properties.

Scripts can be specified as 'const' by adding the "Const" keyword to the scriptname line.
This signals that the object does not contain any data and the game can throw it away at will. Const scripts may not contain any non-const auto properties, states, or any variables.
They may also not be stored in object-level variables.

Scripts can be specified as 'debug only' by adding the "DebugOnly" keyword to the scriptname
line. This signals that all functions defined by this script are only for use in debug scripts and they will be removed from release scripts.

### Script Extension
Extending another script will let you override its functions and events to do something different, or add additional functionality while keeping the functionality of the older script.
The only limitations are that any function or event in the child script whose name matches one in the parent script must have the same return type and parameter list.
### Examples
```papyrus
; MyScript.psc
ScriptName MyScript
```
```papyrus
; HiddenScript.psc This script is hidden from the editor's normal script list, and extends ParentScript
ScriptName HiddenScript Extends ParentScript Hidden
```

## Contents
The rest of the file, after the header, consists of imports, [[Variable Reference#Variable Definition|variable definitions]],
[[Events Reference#Creating a Custom Event|custom event definitions]], [[Property Reference|properties]], [[Group Reference|groups]],
[[State Reference|states]], [[Function Reference|functions]], and [[Events Reference|events]] in any order.
You do not have to define script variables, custom events, properties, functions, states, and events before you use them in the script.
Variables in functions and events, however, must be defined before use.

## Imports
```
'Import' <identifier>
```
The "Import" keyword lets you use global functions and structs in a script without prefixing them with the name of the script they are in.
It can also be used to let you use scripts in namespaces without having to prefix them with their namespace.
Simply use "Import" followed by the name of the script or namespace to import.
If a function, struct, or script name then becomes ambiguous, then you will still have to prefix it with the name of the script or namespace which contains the version you want.
### Examples
```papyrus
; Call MyGlobal() in Utility, with no import
Function MyFunction()
  Utility.MyGlobal()
EndFunction
```
```papyrus
; Call MyGlobal() in Utility, with import
import Utility

Function MyFunction()
  MyGlobal()
EndFunction
```
```papyrus
; Get at MyScript inside the MyNamespace folder, with no import
MyNamespace:MyScript Property MyProp Auto
```
```papyrus
; Get at MyScript inside the MyNamespace folder, with import
import MyNamespace
MyScript Property MyProp Auto
```
```papyrus
; Get at MyStruct inside MyScript, which is inside MyNamespace without import
MyNamespace:MyScript:MyStruct Property MyProp Auto
```
```papyrus
; Get at MyStruct inside MyScript, which is inside MyNamespace, but with import
import MyNamespace:MyScript
MyStruct Property MyProp Auto
```

## Whitespace
Whitespace in Papyrus is unimportant, with the exception of line terminators which are explained below.
Whitespace may be inserted anywhere as long as it doesn't split up a [[Keyword Reference|keyword]],
[[Operator Reference|operator]], [[Literals Reference|literal]] or similar.
### Examples
```papyrus
; Valid use of white space (if perhaps not as readable)
x     =    (10+1*    2 ) as   float
```
```papyrus
; Whitespace between the two equals signs in an equality operator will be interpreted as two equals signs, and fail to compile
x = = 1
```
```papyrus
; Whitespace between the 10 and 12 is interpreted as two numbers, 10 and 12, and not a single number 1012, and fail to compile
10 12
```

## Line Terminators
Papyrus scripts are delineated into lines which determine where one statement ends and another begins.
However, if you have a particularly long statement that you want to put on multiple lines, then you can add a "\" character to the end of the line and continue it on the next line.
Slash characters inside comments are ignored (because everything in a comment is ignored), but you can put a comment after the slash if you wish
### Examples
```papyrus
; Two statements separated by a line terminator
x = 1 + 2
y = 2 * 3
```
```papyrus
; One long statement broken into two lines
x = 1 + 2 \
  + 3 + 4
```
```papyrus
; Slash in this line is ignored, because it is in a comment \
x = 1 + 2 ; This line isn't inside the above comment
```

## Comments
Comments in Papyrus come in three forms: Single line, multi-line, and documentation

### Single-line Comments
```
<single line comment> ::= ';' <any text> <end of line>
```
Single line comments start with ";" and go until the end of the line.
They consume all text after the semicolon, including any backslash characters that would otherwise let you continue onto the following line.
#### Examples
```papyrus
; A simple single line comment
```

### Multi-line Comments
```
<multi-line comment> ::= ';/' <any text> '/;'
```
Multi-line comments start with ";/" and consume any text (including newlines) until it finds "/;"
#### Examples
```papyrus
;/ A simple
Multi-line comment /;
;/ You can also have code in here, if you want to comment it out:
x = 2 * 1
y.DoCoolStuff()
/;
```

### Documentation Comments
```
<documentation comment> ::= '{' <any text> '}'
```
Documentation comments are special and can only appear on the line following a script header, property definition, group definition, struct member definition, or function definition.
Documentation comments start at a "{" character and go until the terminating "}" character, including eating newlines and such.
These comments show up as tooltips in the editor when you mouse over the script in the script picker, or when mousing over a property or struct member in the property editor.
#### Examples
```papyrus
ScriptName MyCoolScript
{Documentation for my cool script here!
I can even use more then one line...}
```
```papyrus
int Property MyProperty Auto
{This property is fun, if you set it to 1, watch cool stuff happen!}
```


# Language Reference Notation
* https://www.creationkit.com/fallout4/index.php?title=Language_Reference_Notation
For simplicity's sake, the pages uses a very simple set of notations to help denote what is a valid Papyrus script. These notations are listed here:

| Notation | Meaning                                                                                                                                                 |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 'text'   | Denotes text that should exist exactly in the definition, like a keyword or operator.                                                                   |
| <text>   | Denotes some element for which there is another reference page. For example, "<identifier>" would indicate any valid Papyrus identifier could go there. |
| [ ]      | Surrounds an optional element. It can exist, or not exist, but not more then one of them.                                                               |
| ( )      | Groups items together, just like in mathematics.                                                                                                        |
| +        | Means that there needs to be one or more of the preceding item                                                                                          |
| *        | Denotes that there should be zero or more of the preceding item                                                                                         |
| ::=      | Separates the name of the rule on the left with the rule's definition on the right                                                                      |


# Identifier Reference
* https://www.creationkit.com/fallout4/index.php?title=Identifier_Reference
```
<identifier> ::= (<letter> | '_') (<letter> | <digit> | '_')*
```
An identifier is simply a name in Papyrus that refers to a [[Variable Reference|variable]], [[Function Reference|function]],
[[Script File Structure|script]], or [[Property Reference|property]].
A valid identifier consists of a letter or underscore, optionally followed by several other letters, digits, or underscores.

### Examples
```papyrus
; Valid identifiers
HelloWorld
_IAmCool
_4You
i
```

```papyrus
; Invalid identifiers
4you
*Star
BFargle%
```

## Namespaces
If the identifier refers to a script, it may have namespaces, separated by colons as follows:
```
<full script name> ::= <identifier> (':' <identifier>)*
```
The last identifier specifies the name of the script, and the identifiers in front of it are the namespaces.
The namespaces are the folders that the script will be found in.
For example, if you have a script in `MyCoolStuff\Quests\MyQuest.psc` the name of the script will be `MyCoolStuff:Quests:MyQuest`.
#### Examples
```papyrus
MyQuestScript
CivilWar:MainQuestScript
Traps:Triggers:TripWire
```


# Namespaces
* https://www.creationkit.com/fallout4/index.php?title=Differences_from_Skyrim_to_Fallout_4#Namespaces

A script can now be put into a "namespace" which lets you organize scripts into subfolders.
Namespaces are designated by separating a series of identifiers with ':' characters.
The namespace must match the path to the script file, relative to the root script folder.

For example, the script `Scripts/Traps/Triggers/Tripwire.psc` would be named `Traps:Triggers:Tripwire`.
If the identifier refers to a script, it may have namespaces, separated by colons as follows:
```
<full script name> ::= <identifier> (':' <identifier>)*
```
The last identifier specifies the name of the script, and the identifiers in front of it are the namespaces.
The namespaces are the folders that the script will be found in.
For example, if you have a script in `MyCoolStuff\Quests\MyQuest.psc` the name of the script will be `MyCoolStuff:Quests:MyQuest`.


# Keyword Reference
* https://www.creationkit.com/fallout4/index.php?title=Keyword_Reference
The following words are Papyrus keywords.
Keywords are *case-insensitive*, and you may not have an [[Identifier Reference|identifier]] that matches them.
* As
* Auto
* AutoReadOnly
* BetaOnly
* Bool
* Const
* CustomEvent
* CustomEventName
* DebugOnly
* Else
* ElseIf
* EndEvent
* EndFunction
* EndGroup
* EndIf
* EndProperty
* EndState
* EndStruct
* EndWhile
* Event
* Extends
* False
* Float
* Function
* Global
* Group
* If
* Import
* Is
* Int
* Length
* Native
* New
* None
* Property
* Return
* ScriptName
* ScriptEventName
* State
* String
* Struct
* StructVarName
* True
* Var
* While


# Operator Reference
* https://www.creationkit.com/fallout4/index.php?title=Operator_Reference
The following are valid operators in the Papyrus language:
```papyrus
 () [] ,  =  +  -
 *  /  %  .  "" !
 == != >  <  >= <=
 || && += -= *= /=
 %= as is
```

## Parenthesis
```
()
```
Parenthesis, when surrounding an [[Expression Reference|expression]], will cause that expression to be evaluated before any operators outside of the parenthesis.
When following a [[Function Reference|function]] name, they denote the parameter list for the function.
#### Examples:
```papyrus
; i will get the value of 9
i = (1 + 2) * 3
```
```papyrus
; call the function MyFunction with a parameter of 10
MyFunction(10)
```


## Square Brackets
```
[]
```
Square brackets are used for [[Array Reference|arrays]]. Either for accessing a specific array element, denoting the size of an array for a new one, or for denoting that a type is an array type.
#### Examples:
```papyrus
; i whatever is in element 0 of the array
i = myArray[0]
```
```papyrus
; define an array of size 10
int[] myArray = new int[10]
```


## Comma
```
,
```
The comma operator separates parameters in a [[Function Reference|function]] definition, or a function call.
#### Examples:
```papyrus
; call the function MyFunction with a parameter of 10 and 20
MyFunction(10, 20)
```


## Math Operators
```
+ - * / %
```
Math operators perform some sort of operation on the two [[Expression Reference|expressions]] it sits between.
Papyrus supports assignment, addition, subtraction, multiplication, division, and integer modulus.
The minus sign is also used for negation (also known as unary minus).
The addition operator can also be used to concatenate ('paste together') strings.
#### Examples:
```papyrus
; i will get the value of 7
i = 1 + 2 * 3
```
```papyrus
; i will get the value of 1
i = 9 % 4
```
```papyrus
; i will get the string "Hello World"
i = "Hello " + "World"
```

### Note
In the past, there was concern about the correctness of the [https://en.wikipedia.org/wiki/Modulo_operation modulo] (`%`) operator when applied to negative integers such as -2,147,483,647 (0x80000001).
Those concerns were unfounded.

''The modulo operator produces correct results in all cases'', but it must be understood that the result will have the sign of
the dividend in Papyrus (as in Java and many other languages), therefore `3 % 2 == 1` and `-3 % 2 == -1`.

A specific case of concern was the calculation necessary to isolate the low-order 3 bytes (6 nibbles, or 24 bits) of an integer,
which requires a modulo operation with a divisor of 2^24 (AKA 0x01000000 or 16,777,216). When that modulo operation is applied to dividends in
the range -2,147,483,647 (0x80000001) to -1 (0xFFFFFFFF), inclusive, the results correctly range from -16,777,215 (0xFF000001) to -1 (0xFFFFFFFF).
However, the goal of isolating the low-order 3 bytes of the integer (performing an operation equivalent to a bit-wise AND with 0x00FFFFFF) is ''not'' met
in those cases. In order to meet that goal, negative values must be handled specially. For example:

```papyrus
int Function getLow3Bytes(int i)
{Set the high 8 bits of i to zero, and return the low 24 bits intact.
 Equivalent to "i & 0x00FFFFFF" in C, Java, etc.}
    if i < 0
        ; Force i to be a positive number, by changing its high bit (bit 32) from 1 to 0.
        i += 0x80000000
    endIf
    return i % 0x01000000
EndFunction
```

Such emulation of bit-wise operations using mathematical operations is a little more complicated when the high bit must be preserved:

```papyrus
int Function getHighByteAsLowByte(int i)
{Return the high byte of i as a value between 0 and 255 (0x00-0xFF), inclusive.
 Equivalent to "i >> 24 & 0xFF" in C, Java, etc.}
    if i < 0
        ; Force i to be a positive number, by changing its high bit (bit 32) from 1 to 0.
        ; Then divide by 0x01000000 (16,777,216), which is now equivalent to a right shift of 24 bits.
        ; Finally, restore the value of the high bit we cleared, now that it is bit 8 and cannot affect the sign.
        return (i + 0x80000000) / 0x01000000 + 0x80
    endIf
    return i / 0x01000000
EndFunction
```

## Dot
```
.
```
The dot operator goes after a variable name to let you call [[Function Reference|functions]] on it,
or to access [[Property Reference|properties]] or [[Struct Reference#Struct Members|struct members]].
#### Examples:
```papyrus
; Call the function on the variable
myVariable.MyFunction()
```
```papyrus
; Set the property to 10
myVariable.MyProperty = 10
```

## Double Quotes
```
""
```
Double quotes surround a [[Literals Reference#String Literals|string literal]].
#### Examples:
```papyrus
; A basic hello world string
hello = "Hello World!"
```

## Logical Operators
 ! || &&
Logical operators evaluate to true or false values, based on their [[Expression Reference|expressions]].
* The NOT operator (!) will be true if its single expression (to the left of the operator) is false, and false if it is true.
* The OR operator (||) will be true if one of the expressions to its left and right are true, and will short-circuit if the left expression is true (it will not evaluate the right expression at all).
* The AND operator (&&) will be true if both of the expressions to its left and right are true, and will short-circuit if the left expression is false (it will not evaluate the right expression at all).
#### Examples:
```papyrus
; i gets true if both a and b are true
i = a && b
```
```papyrus
; i gets true if a is false
i = !a
```

## Comparison Operators
```
== != < > <= >=
```
The comparison operators compare both [[Expression Reference|expressions]] to their left and right, and return a boolean value based on the operator used.
If floating-point values are being compared, a tiny epsilon value is accounted for to conteract floating-point error.
If string variables are being compared, the comparison is case-insensitive.
* Equality (==) returns true if both expressions have equal values.
* Inequality (!=) returns true if both expressions have inequal values.
* Less-than (<) returns true if the right expression's value is smaller then the left expression's value.
* Greater-than (>) returns true if the right expression's value is larger then the left expression's value.
* Less-than or equal to (<=) returns true if the right expression's value is smaller than or equal to the left expression's value.
* Greater-than or equal to (>=) returns true if the right expression's value is larger than or equal to the left expression's value.
#### Examples:
```papyrus
; i will get true if a is greater then b
i = a > b
```
```papyrus
; i will get true if a is equal to b
i = a == b
```

## Assignment Operators
```
= += -= *= /= %=
```
Assignment operators assign the value from the right [[Expression Reference|expression]] to the [[Variable Reference|variable]] (or [[Property Reference|property]]) from the left expression.
If the equal sign starts with one of the math operators, then the right expression's value will be added to the current value of the left expression, and then assigned to the left expression.
Note that if the left expression is a property, then both the property's get and set functions will be called.
#### Examples:
```papyrus
; assign 10 to i
i = 10
```
```papyrus
; add 1 to the current value of i, and assign it to i
i += 1
```

## Cast
```
as
```
The [[Cast Reference|cast]] operator attempts to cast the value from the left [[Expression Reference|expression]] to the type to the right of it, and returns the resulting value.
#### Examples:
```papyrus
; cast a to a float and assign it to i
i = a as float
```

## Type Check
```
is
```
The [[Cast Reference|type check]] operator checks to see if the value from the left [[Expression Reference|expression]] is the type specified to the right of it, and returns true or false.
If the type is a base type, like int, bool, or float, the check is strict and will only return true if the type exactly matches (a float is not an int, for example).
If the type is an object type, then the check is loose and will return true if the object would be successfully cast to the type (an ObjectReference is a Form).

#### Examples:
```papyrus
; check to see if myObject is an ObjectReference
if myObject is ObjectReference
	Debug.Trace("I got an object reference!")
endIf
```


## Operator Precedence
Operator precedence is listed in the following table, from highest to lowest.

| Operator                     |                                                       |
| ---------------------------- | ----------------------------------------------------- |
| `()`                         | Mathematical parenthesis                              |
| `.`                          | Dot operator (for accessing functions and properties) |
| `as` `is`                    | Cast operators                                        |
| `-` `!`                      | Unary minus and logical NOT                           |
| `*` `/` `%`                  | Multiplication, division, and modulus                 |
| `+` `-`                      | Addition and subtraction                              |
| `==` `!=` `>` `<` `>=` `<=`  | Comparison operators                                  |
| `&&`                         | Logical AND                                           |
| `\|\|`                       | Logical OR                                            |
| `=` `+=` `-=` `*=` `/=` `%=` | Assignment                                            |



# Array Reference
* https://www.creationkit.com/fallout4/index.php?title=Array_Reference
* https://www.creationkit.com/fallout4/index.php?title=Category:Arrays
Arrays are values that contain several other values, indexed by a 0-based number.
(0 is the first element, 1 in the second, and so on).

## Array Type
```
<array type> ::= <element type> '[' ']'
```
An array type is denoted by adding a pair of empty brackets after the type of the elements.
The element type may only be a non-array type, so multi-dimentional arrays are not allowed.
These types can be used anywhere else other types are used - as parameter, return, [[Variable Reference|variable]], and [[Property Reference|property]] types.
### Examples
```papyrus
; An array of integers
int[]
```
```papyrus
; An array of MyObjects
MyObject[]
```

## Array Creation
```
<array creation> ::= 'new' <element type> '[' <expression> ']'
```
To create an array, use the "new" keyword, followed by the type and size. The Size is denoted by the integer between the two square brackets, but that number may come from an expression or variable.
The initial value of each element will be the [[Default Value Reference|default value]] for the type.
If you make an array property, then the Creation Kit will determine the size of the array by how many elements are put into it.
Note that this cannot appear in the script outside of a function.
### Examples
```papyrus
; Create an array of 20 floats
float[] x = new float[20]
```
```papyrus
; Create an array of 5*count MyScripts
MyScript[] x = new MyScript[5 * count]
```

## Array Length
```
<array length> ::= <expression> '.' 'Length'
```
To get the length of an array, you can access the read-only length property on the [[Variable Reference|variable]] holding the array.
If the variable is None, the length will still succeed, but return 0.
Note that the last valid index in an array is the length of the array, minus 1.
### Examples
```papyrus
; Get the length of our array
int[] myArray = new int[10]
x = myArray.Length ; x will get 10
```
```papyrus
; Get the length of an uninitialized array (None)
float[] myArray
x = myArray.Length ; x will get 0
```

## Array Elements
```
<array access> ::= <expression> '[' <expression> ']'
```
To get a specific array element, just put the index of the element you want between two square brackets.
This value can also come from an [[Expression Reference|expression]], or a return value of a [[Function Reference|function]], or something else.
The valid elements in an array are from 0 to the length minus 1.
### Examples
```papyrus
; get the first element in the array
x = myArray[0]
```
```papyrus
; get the last element of the array
x = myArray[myArray.Length - 1]
```

## Array Functions
Several additional functions are available for arrays, listed below:
* [Add - Array](https://www.creationkit.com/fallout4/index.php?title=Add_-_Array)
* [Clear - Array](https://www.creationkit.com/fallout4/index.php?title=Clear_-_Array)
* [Find - Array](https://www.creationkit.com/fallout4/index.php?title=Find_-_Array)
* [FindStruct - Array](https://www.creationkit.com/fallout4/index.php?title=FindStruct_-_Array)
* [Insert - Array](https://www.creationkit.com/fallout4/index.php?title=Insert_-_Array)
* [Remove - Array](https://www.creationkit.com/fallout4/index.php?title=Remove_-_Array)
* [RemoveLast - Array](https://www.creationkit.com/fallout4/index.php?title=RemoveLast_-_Array)
* [RFind - Array](https://www.creationkit.com/fallout4/index.php?title=RFind_-_Array)
* [RFindStruct - Array](https://www.creationkit.com/fallout4/index.php?title=RFindStruct_-_Array)




# Cast Reference
* https://www.creationkit.com/fallout4/index.php?title=Cast_Reference
```
<cast> ::= <expression> 'as' <type>
<type check> ::= <expression> 'is' <type>
```
Casting an expression from one type to another allows you to perform additional manipulations on the object, or hand it off to a function or property that expects a different type.
The "is" operator checks to see if the expression to the left is the type requested.
The check is strict for base types (bool, int, etc) but loose for object types (Form, Alias, etc). The various types of casts are listed below:

## Cast to Boolean
* **Compiler auto-cast from:** Anything
Anything in Papyrus can be cast to a boolean.
The result that you get depends on the type of object that you are casting from, according to the following table.

| Expression type | Resulting boolean                                              |
| --------------- | -------------------------------------------------------------- |
| Int             | True if the integer is non-zero                                |
| Float           | True if the float is non-zero (accounting for a small epsilon) |
| String          | True if the string isn't empty                                 |
| Objects         | True if the object isn't None                                  |
| Arrays          | True if the array is 1 element or longer in size               |
| Structs         | True if the struct isn't None                                  |
| Var             | Whatever the contents of the variable would cast to            |

### Examples
```papyrus
; x gets true
x = 1 as bool
```
```papyrus
; x gets false
x = "" as bool
```
```papyrus
; x gets true
x = new int[5] as bool
```

## Cast to Int
* **Compiler auto-cast from:** Nothing
Floats, strings, and vars can be cast to integers.
Floating point values will be truncated, and strings will convert to their integer representation, if it has one (otherwise 0).
Vars will convert to whatever their contents would convert to, or 0 if their contents cannot be cast.
### Examples
```papyrus
; x gets 10
x = 10.5 as int
```
```papyrus
; x gets 5
x = "5 little dwarves!" as int
```

## Cast to Float
* **Compiler auto-cast from:** Int
Integers, strings and vars can be cast to floats.
Integers will simply be their floating point equivalents, and strings will convert to their float representation, if it has one (otherwise 0.0).
Vars will cast to whatever their contents would have cast to, or 0.0 if their contents won't cast to floats.
### Examples
```papyrus
; x gets 15.0
x = 15 as float
```
```papyrus
; x gets 10.34
x = "10.34" as float
```

## Cast to String
* **Compiler auto-cast from:** Anything
Anything can be cast to strings.
The result that you get depends on the type of object that you are casting from, according to the following table.

| Expression type | Resulting string                                                                                                                                         |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bool            | "True" or "False" depending on the value                                                                                                                 |
| Int             | The string version of the integer                                                                                                                        |
| Float           | The string version of the float                                                                                                                          |
| Objects         | A string representing the object in the format: `[ScriptName <EditorID (FormID)>]`                                                                       |
| Arrays          | A list of elements in the array separated by commas, formatted as above, and possibly truncated with a "..." if too long for the internal string buffer. |
| Structs         | A list of the values in the struct separated by commas, and possibly truncated with a "..." if too long for the internal string buffer.                  |
| Var             | Whatever the contents of the var would cast to                                                                                                           |

### Examples
```papyrus
; x gets "15"
x = 15 as string
```
```papyrus
; x gets "[0, 0, 0]"
x = new int[3] as string
```

## Cast to Object
* **Compiler auto-cast from:** Child object
Only other objects or vars can be cast to objects, and only if that object is a direct child or parent of the one being cast.
If you are casting from the parent object to the child one, the cast may fail if it isn't actually an instance of the child object, in which case the result will be None.
If you attempt to cast a non-object var to an object, the result will also be None.

### Examples
```papyrus
; x gets the parent object
x = ChildVariable as ParentObject
```
```papyrus
; x gets the child object if it is one, otherwise None
x = ParentVariable as ChildObject
```
```papyrus
; If the alias is an actual actor, you can cast the alias to actor to with functions like [[StartCombat()]]. (Functions that expect actors to be called on them.)
MyAlias.GetReference() as Actor
```
```papyrus
; When needing to cast a Quest to its quest script, first make a property.
Quest property MyQuest auto
; Then use this line:
MyQuest as MyQuestScript
```
```papyrus
; Same can be done with GetOwningQuest() for objects directly attached to the Quest.
GetOwningQuest() as MyQuestScript
; When calling them, they must be placed in parenthesis.
```

## Cast to Array
* **Compiler auto-cast from:** Nothing
Arrays can cast to other arrays, but only explicitly, and only if their elements could be cast.
Casting arrays makes a copy of the array, and elements that fail to cast will end up as None, 0, or equivalent.

### Examples
```papyrus
; x gets a copy of myArray cast as an array of forms - elements that don't cast are converted to None
x = myArray as Form[]
```

## Cast to Struct
* **Compiler auto-cast from:** Nothing
Nothing can be cast to a struct.

## Cast to Var
* **Compiler auto-cast from:** Everything but arrays
Everything except arrays can be cast to the var type.
The variable will then internally hold that value and remember what type it is.
### Examples
```papyrus
; x gets the value of myInt, and will return that value when cast back to an int
x = myInt as var
```


# Default Value Reference
* https://www.creationkit.com/fallout4/index.php?title=Default_Value_Reference
Every variable in Papyrus starts with a default value, based on its type.
The default values for each type are listed below:

| Type    | Default Value |
| ------- | ------------- |
| Bool    | `false`       |
| Int     | `0`           |
| Float   | `0.0`         |
| String  | `""`          |
| Objects | `none`        |
| Arrays  | `none`        |
| Structs | `none`        |
| Var     | `none`        |


# Expression Reference
* https://www.creationkit.com/fallout4/index.php?title=Expression_Reference
```
<expression>       ::= <and expression> ('||' <and expression>)*
<and expression>   ::= <bool expression> ('&&' <bool expression>)*
<bool expression>  ::= <add expression> (<comparison operator> <add expression>)*
<add expression>   ::= <mult expression> (('+' | '-') <mult expression>)*
<mult expression>  ::= <unary expression> (('*' | '/' | '%') <unary expression>)*
<unary expression> ::= ['-' | '!'] <cast atom>
<cast atom>        ::= <dot atom> ['as' <type>]
<dot atom>         ::= (<array atom> ('.' <array func or id>)*) | <constant>
<array atom>       ::= <atom> ['[' <expression> ']']
<atom>             ::= ('(' <expression> ')') | ('new' <type> '[' <int> ']') | <func or id>
<array func or id> ::= <func or id> ['[' <expression> ']']
<func or id>       ::= <function call> | <scriptType> | 'length'
```
The basic expression is an arrangement of [[Operator Reference|operators]], [[Function Reference|function calls]], and [[Variable Reference|variables]] chained together in such a way to do some work.
These operations follow the [[Operator Reference#Operator Precedence|rules of precedence]] to determine which gets executed first.

=== Examples ===
```papyrus
; Add 2 to the value of 4 times 10 (result is 42)
2 + 4 * 10
```
```papyrus
; Add 2 to 4, and multiply by 10 (result is 60)
(2 + 4) * 10
```
```papyrus
; Call a function and get a property from the results
MyFunction().MyProperty
```
```papyrus
; Get the first element in the array returned by the function after a cast
(MyVariable as MyObject).MyFunction()[0]
```


# Flag Reference
* https://www.creationkit.com/fallout4/index.php?title=Flag_Reference
Flags are words that can be applied to a [[Script File Structure|script]] itself, [[Property Reference|properties]], [[Variable Reference|variables]], or [[Function Reference|functions]].
The flags may change how something compiles and provide additional information to the game or Creation Kit.

## Script Flags
* Conditional: Flags this script as viewable by the condition system. The Creation Kit will not let you attach more then one conditional script to the same object.
* Const: Flags this script as const. Const scripts may not contain non-const variables, non-const auto properties, or states. Const scripts cannot be stored in script variables.
* DebugOnly: Flags this script as debug-only. All functions in this script will be compiled out in release builds when used in other scripts.
* BetaOnly: Flags this script as beta-only. All functions in this script will be compiled out in final builds when used in other scripts.
* Hidden: Hides this script from the normal list of scripts in the Creation Kit that shows when someone wants to attach a script to an object. This is usually used for things that aren't intended to be attached to anything by the user (like fragments), or by base scripts that don't do anything on their own except to be extended by a non-hidden script.
* Native: Flags this script as native. Native scripts may not contain data or states. Non-native scripts may not define new events or native functions.
* Default: Flags this script as a "default" script. Has no effect other then to be classified as such in the Creation Kit's add script window for ease of finding it.

## Property Flags
* Conditional: (Auto properties only) Flags the hidden variable of an auto property to be visible to the condition system. The script must also have the conditional flag.
* Const: (Auto properties only) Flags this property's value as const. The property's value can only be changed in the editor and will not be loaded from save games (so the editor-given value will always be used, even if saved with a different one)
* Hidden: Hides this property from the property window. Usually used for values you don't want the Creation Kit to change, but which you want other scripts to view.
* Mandatory: Causes the editor to issue a warning if this property isn't filled. Will also show unfilled mandatory properties as red in the property window, and warn the user if they attempt to close the property window without filling said properties.

## Variable Flags
* Conditional: Flags the variable to be visible to the condition system. The script must also have the conditional flag.
* Const (non-struct members only): Flags this variable's value as const. The variable's value must be set on the same line it is defined in the script and will not be loaded from save games (so the script-given initial value will always be used, even if saved with a different one)
* Hidden (struct members only): Hides this variable from the property window. Usually used for values you don't want the Creation Kit to change, but which you want other scripts to view.

## Group Flags
* CollapsedOnRef: The group will appear collapsed by default when the properties window is viewed on a reference.
* CollapsedOnBase: The group will appear collapsed by default when the properties window is viewed on a base object.
* Collapsed: The group will always appear collapsed by default

## Function Flags
* DebugOnly: Flags this function as debug-only. This function will be compiled out in release builds when called.
* BetaOnly: Flags this function as beta-only. This function will be compiled out in final builds when called.



# Group Reference
* https://www.creationkit.com/fallout4/index.php?title=Group_Reference
A group is a collection of [[Property Reference|properties]] that show up in the editor and in-game collectively for organizational purposes.
They have no effect on how the script is written or behaves. Groups and properties in groups are the only time order of items in the source code is preserved in Papyrus.

## Group Definition
```
 <group> ::= 'Group' <identifier> <flags>
                  (<property>)+
                'endGroup'
```
A group must contain at least one property, and its name must be unique in the same source file.
If its name matches a group in a parent script, then the contents of the two groups will be merged.
The order of groups in the source file is preserved when displayed in the editor and game, as well as the order of properties inside the groups.

### Examples
```papyrus
Group MyGroup
	{A group containing properties}
	int Property FirstProperty auto
	float Property SecondProperty auto
EndGroup
```
```papyrus
Group MyOtherGroup CollapsedOnRef
	{Another group, which will appear collapsed by default when viewed on a ref in the editor}
	int Property TheFirstOne auto  ;Will appear first, even though it alphabetically sorts second
	int Property SecondOne auto
EndGroup
```

## Ordering
The order of groups in the source file will be preserved, as will the order of properties inside the group.
Any properties outside a group will not have their order preserved (and are implicitly in the "ungrouped group" with no name).
By default, the game and editor will sort groups appearing in the parent script first, then in the child script.
And if two groups are merged (due to having the same name), again the parent properties will appear first.

## Flags
Flags control behavior of groups in the properties window of the editor.
*See: [[Flag_Reference#Group_Flags|Flag Reference]]

### Examples
```papyrus
Scriptname ParentScript
Group ParentGroup
	int Property ParentProperty auto
EndGroup
```
```papyrus
Scriptname ChildScript extends ParentScript
Group ChildGroup
	int Property ChildProperty auto
	float Property AProperty auto
EndGroup

Group ParentGroup
	int Property ChildProperty1 auto
EndGroup
```

In the editor and game, they will appear as follows (sorting parent first).
```
ParentGroup
	ParentProperty
	ChildProperty1
ChildGroup
	ChildProperty
	AProperty
```


# Papyrus Naming Conventions
* https://www.creationkit.com/fallout4/index.php?title=Papyrus_Naming_Conventions

There doesn't appear to be any conformity to conventions with regard to local and script variables.
However some conventions are used more than others.

## Hungarian Notation:
* a --> function argument
* k --> object
* b --> boolean
* i --> integer
* f --> float
* s --> string
* p --> pointer (carryover from internal code, inconsistency, should not be used)
* r --> reference (carryover from internal code, inconsistency, should not be used)

#### Example
```papyrus
 Function MyFunction(int myNum, akActionRef)
 ak = Function Argument Object.
```

#### Casing
* Properties tend to be upper CamelCase.
* Script variables tend to be upper CamelCase.
* Local variables tend to be lower camelCase.
* ReferenceAlias properties always have the "Alias_" prefix.
* Read-only properties are usually ALL_CAPS_WITH_UNDERSCORE.




# Property Reference
* https://www.creationkit.com/fallout4/index.php?title=Property_Reference
A property is a pair of [[Function Reference|functions]] (or, sometimes, only one function) that looks and behaves kind of like a [[Variable Reference|variable]].
You can read a value from it, or assign a new one, just like a variable, assuming that it's allowed.
There are three kinds of property, the full property, the auto property, and the auto read-only property.
All three of them appear the same to an external script.
You can kind of think of them as public variables, but where the owning script can control how they are used.

## Full Property
```
<property> ::= <type> 'Property' <identifier> <flags>*
                 <function>
                 [<function>]
               'endProperty'
```
The full property gives you full control over exactly what the property does and what it does or does not allow.
The functions inside the property definition are normal functions, with the exception that they must be either a "Get" function
(which returns the same type as the property and takes no parameters), or a "Set" function (which returns nothing and takes a single parameter of the same type as the property).
You may omit either one of them, but at least one must exist.

When someone assigns a value to the property, it will call the set function, passing in the desired value.
When someone tries to get the value a property holds, it will call the get function and take the result.
If the set function does not exist, then no one can write to the property. If the get function does not exist, then no one can read from it.

If you want the property to show up in the editor, it should at least have a set function, and not have the hidden [[Flag Reference|flag]].
### Examples
```papyrus
int myValue = 0 ; Private, like all variables
int Property ValueProperty ; Publicly accessible, but won't let you set a value less then 0
  Function Set(int newValue)
    if newValue >= 0
      myValue = newValue
    endIf
  EndFunction
  int Function Get()
    return myValue
  EndFunction
EndProperty
```
```papyrus
int myValue = 0 ; Private
int Property ReadOnlyValue ; Publicly accessible, but this one won't let anyone set it
  int Function Get()
    return myValue
  EndFunction
EndProperty
```

## Auto Property
```
<auto property> ::= <type> 'Property' <identifier> ['=' <constant>] 'Auto' <flags>*
```
An auto property is, for all intents and purposes, a public variable.
It will create a hidden variable and hidden get and set functions that manipulate it, so you don't have to.
It may optionally be initialized with a value using the same syntax as an object variable.
There are also internal optimizations that make these properties more efficient than the "full" type.

Auto properties may not be defined in native scripts.

An auto property is made immutable by adding "Const" to the end of the definition line.
The value of a "Const" property can only be set in the editor, so any value recorded in a save game will be ignored, allowing changes to the master file to override save game data.
### Examples
```papyrus
; Make an auto property that exposes a float value, and initialize it with 1.0
float Property MyProperty = 1.0 Auto
```

## Auto Read-Only Property
```
<auto read-only property> ::= <type> 'Property' <identifier> '=' <constant> 'AutoReadOnly' <flags>*
```
An auto read-only property is simply a publicly accessible value that cannot be changed.
For obvious reasons, it must be assigned a value when declared.
There are also internal optimizations that make these properties more efficient than other properties.
### Examples
```papyrus
; Make an auto read-only property that exposes a string and cannot be changed
string Property Hello = "Hello world!" AutoReadOnly
```


# Function Reference
* https://www.creationkit.com/fallout4/index.php?title=Function_Reference
Functions are units of work that are larger then a single expression, and may take various parameters and return a value to their caller.

## Function Definition
```
<function> ::= <function header>
               [<function block>
               'endFunction']
```
Function headers must always be followed by a block and an "EndFunction" [[Keyword Reference|keyword]], unless they are native functions (which are exposed by the game).

### Function Header
```
<function header> ::= [<type>] 'Function' <identifier> '(' [<parameters>] ')' ('global' | 'native')* <flags>*
```
A function header starts (optionally) with the return type of the function, and is then followed by the name of the function, its parameters (if any), and any modifiers and flags.

The [[Identifier Reference|identifier]] used to name the function cannot conflict with any other function in the current script.
If the identifier matches a function in the parent script, then the return type and parameters much match
the parent script's version of the function - and the function will override the parent's function.

The "Global" flag indicates a function that does not actually run on an in-game object, and has no "Self" variable.
The "Native" flag indicates a function that does not have a function body, because the function is implemented by the game itself.
If you add the native flag to a function the game does not expose, the compiler won't complain, but the game will error at you.
The same flag cannot be specified more then once.

* Native functions may not be defined in non-native scripts
* Debug-only functions may be defined by adding "DebugOnly" to the end of the function definition line. Any calls to these functions will be removed in release script builds.
* Beta-only functions may be defined by adding "BetaOnly" to the end of the function definition line. Any calls to these functions will be removed in final script builds.

### Parameters
```
<parameters> ::= <parameter> (',' <parameter>)*
<parameter>  ::= <type> <identifier> ['=' <constant>]
```
The parameter list is a comma-separated list of types and identifiers that indicate the various parameters that a function takes.
Each parameter may be optionally followed by an equals sign and a constant, which indicates that the parameter has a default value.
If a parameter has a default value, every parameter after it must also have a default value.

Parameters are essentially [[Variable Reference|variables]] the function has access to that the caller gives initial values to.

#### Special Parameter Types
All three of these "types" will only accept raw string literals and no variables.
The compiler will then check the value against some part of the type passed as the previous parameter or, if there is no previous parameter, the type the function was called on.
* ScriptEventName: The compiler will check the string against the list of events that could be sent by the object.
* CustomEventName: The compiler will check the string against the list of custom events that could be sent by the object.
* StructVarName: The compiler will check the string against the list of variable names in the struct.

### Function Block
```
<function block> ::= <statement>*
```
The function block contains zero or more [[Statement Reference|statements]].
This performs the actual work of the function.

### Examples
```papyrus
; A simple function that adds the two values together and returns the result
; Global, because it doesn't need a self variable
int Function AddTwo(int a, int b) global
  return a + b
endFunction
```
```papyrus
; A function that increments a value on this script by the specified amount.
; The amount has a default value of 1 (so the caller doesn't have to pass it)
Function IncrementValue(int howMuch = 1)
  myValue += howMuch
endFunction
```

## Special Variables
There are two special variables in a function, but only in a non-global one.
"Self" refers to the instance of the script that the function is running on, and is useful if you want to pass yourself off to another function somewhere else.

"Parent" is only used to call a parent script's version of a function, in the case where you extend the parent.

### Examples
```papyrus
; Pass our self off to another function
SomeObject.OtherFunction(self)
```
```papyrus
; Call the parent's version of DoStuff, ignoring our local definition
Parent.DoStuff()
```

## Calling Functions
* Global function: `[<scriptType> '.'] <identifier> '(' [<parameters>] ')'`
* Non-global function: `[<expression> '.'] <identifier> '(' [<parameters>] ')'`

Calling a function simply involves using the function's [[Identifier Reference|identifier]], followed by parenthesis, and any parameters that the function takes.
The return value of the function is the result of the function call and can be assigned to a variable, or used to call another function or property.

If you are calling a global function and the function's owning script isn't the current script or isn't [[Script File Structure#Imports|imported]],
then you must prefix it with the name of the script the function resides in.

If you are calling a non-global function and it isn't on yourself, then you must prefix it with the object you want to call it on.

### Parameters
```
<parameters> ::= <parameter> (',' <parameter>)*
<parameter>  ::= [<identifier> '='] <expression>
```
The parameter list is a comma-separated list of expressions in the same order as the parameters are listed in the function definition.
If a parameter is optional, it does not have to be passed (the default value is inserted by the compiler into the call location).
You may specify parameters out of order by prefixing the expression with the identifier of the parameter (matching the name of the parameter in the definition) followed by an equals sign.

### Examples
```papyrus
; Call the function: MyFunction(int a, int b) and get the result and put it in x
x = MyFunction(1, 2)
```
```papyrus
; Call the function DefaultFunction(float a, float b, float c = 0.0, float d = 1.0) on MyObject,
; but only pass in the first three parameters
MyObject.DefaultFunction(4.0, 2.0, 1.0)
```
```papyrus
; Call the function DefaultFunction(float a, float b, float c = 0.0, float d = 1.0), but specify
; argument d out of order because we want c to keep the default it has
DefaultFunction(5.0, 2.4, d = 2.0)
```
```papyrus
; Call the global function MyGlobal() in the Utility script
Utility.MyGlobal()
; Call the global function MyGlobal() in the Utility script in the MyMod namespace
MyMod:Utility.MyGlobal()
```


# Events Reference
* https://www.creationkit.com/fallout4/index.php?title=Events_Reference
Events are special [[Function Reference|functions]] that the game will call when something happens.
Note that simply defining an event won't make the game call it, you must follow the name and argument list of an event that the game [[Category:Events|already sends you]]

New events may not be defined in non-native objects to avoid typos being recognized as new events.

## Event Definition
```
<event> ::= (<event header> | <remote event header>)
            [<function block>
            'endEvent']
```
Function headers must always be followed by a standard [[Function Reference#Function Block|function block]] and "EndEvent", unless they are native (which are handled by the game).

### Event Header
```
<event header> ::= 'Event' <identifier> '(' [<parameters>] ')' ['Native'] <flags>*
```
The event header is identical to the [[Function Reference#Function Header|function header]], but does not allow for return types or allow for the "Global" flag.

### Remote Event Header
```
<remote event header> ::= 'Event' <object type> '.' <identifier> '(' <sender parameter> [',' <parameters>] ')' ['Native'] <flags>*
```
The sender parameter must be the same type as the type specified in the event name, and it is followed by the parameters that the event on the remote object sends.
The identifier must be the name of an event defined on the object type, and it must not be defined in a parent object type.
In other words, the object type must be the least-derived type that contains the event.

### Custom Event Header
```
<custom event header> ::= 'Event' <object type> '.' <identifier> '(' <sender parameter> ',' <args parameter> ')' ['Native'] <flags>*
```
The sender parameter must be the same type as the type specified in the event name, and must be followed by an arguments parameter of type "Var[]".
The identifier must be the name of the custom event defined in the object type.

### Parameters
The parameters are identical to the [[Function Reference#Parameters|function parameter list]], but should match the data that the game will send to the event.

### Examples
```papyrus
; A simple activate event handler
Event OnActivate(ObjectReference akActivator)
  PlayAnimation("CoolStuff")
endEvent
```

An example of a remote event handler:
```papyrus
Event ObjectReference.OnActivate(ObjectReference akSender, ObjectReference akActivator)
  PlayAnimation("CoolStuff")
endEvent
```

An example of a custom event handler:
```papyrus
Event MyQuestScript.MyCustomEvent(MyQuestScript akSender, Var[] akArgs)
  Debug.Trace("Got MyCustomEvent from " + akSender + " with arguments " + akArgs)
endEvent
```

## Creating a Custom Event
```
'CustomEvent' <identifier>
```
The "CustomEvent" keyword defines a new custom event that this script can send, kind of like a variable.
Whenever someone defines a custom event receiver function, or passes a custom event name to a function, it is checked against this particular element.
You cannot define a custom event with the same name as any other function or event in your script, or your parent script.

### Examples
```papyrus
; Define a MyCustomEvent event
CustomEvent MyCustomEvent
```

## Special Variables
Event special variables are identical to a non-global [[Function Reference#Special Variables|function's]].

## Calling Events
Calling events is identical to calling a [[Function Reference#Calling Functions|function]].
Remote and custom events may not be directly called. Directly calling an event will not trigger remote events on other scripts.



# State Reference
* https://www.creationkit.com/fallout4/index.php?title=State_Reference
A "state" is a mode that a script can be put in which will cause different versions of [[Function Reference|functions]] or [[Events Reference|events]] to be called.

## State Definition
```
<state> ::= ['Auto'] 'State' <identifier>
              <function or event>*
            'EndState'
```
A state is defined by using the "State" [[Keyword Reference|keyword]] (optionally prefixed with "Auto"), followed by the [[Identifier Reference|identifier]] that represents the state.
It then contains zero or more functions or events, and ends with the "EndState" keyword.

## Auto States
By prefixing the state with "Auto" the script will start in that state (And no [[OnBeginState]] will be sent).
Only one state may be auto in a script.
A child script's auto state takes precedence over a parent's, but if the child has no auto state, the parent's will be used.

## The "Empty" State
Any function or event defined outside of a state block is said to be in the "empty state".
This is the version of the function that is used when the script is not in any state, or when the current state does not implement an override for a function.

Every function implemented in a state must also be implemented (with an identical name, return type, and parameter list) in the empty state in either the current script or a parent.

## Switching States
To switch a script's state, call [[GotoState - All Scripts|GotoState]], passing in the name of the state to switch to as a string.
The state does not have to exist on the destination script.
To switch to the empty state, pass in the empty string.

## Getting Current State
To get the current state, call [[GetState - All Scripts|GetState]]. It will return the current state name as a string.

## How States Affect Functions And Events
The function or event that is picked to run is determined by the following algorithm:
* Check current script's state for the function
* Check parent script's state for the function
* Check current script's empty state for the function
* Check parent script's state for the function

## Examples
```papyrus
; Define a function and a state with an override
int Function MyFunction()
  Return 1
EndFunction

State MyState
  int Function MyFunction() ; Name, parameters, and return type must match empty state version
    Return 2
  EndFunction
EndState

Function CallMyFunction()
  int x = MyFunction() ; Gets 1 when the script first starts up (not in a state)
  GotoState("MyState")
  x = MyFunction() ; Gets 2
  GotoState("WrongState")
  x = MyFunction() ; Gets 1 (fallback because state doesn't exist in this script, but might in a child)
  GotoState("")
  x = MyFunction() ; Gets 1 (empty state)
EndFunction
```
```papyrus
; Changing the state in the above example to have MyState be the auto state
Auto State MyState
  int Function MyFunction() ; Name, parameters, and return type must match empty state version
    Return 2
  EndFunction
EndState

; Now x in CallMyFunction() will get 2, 2, 1, 1 because the script starts in MyState
```
