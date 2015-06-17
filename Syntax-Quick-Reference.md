#Directives
* Set Variable `#set($variable = EXPRESSION)`
* Set Property `#set($variable.Property = EXPRESSION)`
* If `#if(EXPRESSION)TrueContent#end` `#if(EXPRESSION)TrueContent#else FalseContent #end`
* If with multiple conditions `#if(EXPRESSION)First#elseif(EXPRESSION)second #else Fallback#end`

##References
* Variable: `$variable`
* Property: `$variable.Property`
* Method: `$variable.Method(ARGUMENTS)` (Where Arguments is a list of - or more Expressions separated by commas)
* Silent:   `$!reference` 
* Formal:   `${reference}`
* Silent Formal: `$!{reference}`

##Expressions
Type                | Example Syntax
--------------------|-----------
Reference:          | `$variable` `$variable.Property` `$variable.Method(ARGUMENTS)`
String              | `'Hello World'`
Interpolated String | `"Hello $name"`
Integer             | `1` `-75`
Decimal             | `23.45` `-72.32`
Boolean Literal     | `true` `false`
List                | `[1, $foo, "Hello"]`
Range               | `[-2..2]` `[1..$count]`
Maths               | `1 + 2.2` `3 - 6` `4 -5` `6 / 3` `5 % 3`
Logical             | `$a && $b` `$c || $d` `!$e`
Equality            | `$a == $b` `$c != 'hello'`
Comparison          | `$i > 0` `10 < $x` `1.5 >= 4.9` `$x <= $y`
Negation                 | `!$bar`