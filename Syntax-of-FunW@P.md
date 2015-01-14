# Syntax of funW@P
====================
funW@P supports mathematical and logical (boolean) operations.
The language has native support for higher order functions and parallel
programming.

##Keywords


|       |      | |
| ------------- |:-------------:| -----:|
|  **int**     | **bool**      | **fun**    |
|  **url**     | **true**      |  **false** |
| **while**    | **if**        |  **else** |
| **return**   | **main**      | **var**    | 
|  **println** | **async**     | **dasync** |

##Types 
In fun funW@P there are four primitive types :
* **int**   
* **bool**    can be `true` or `false`.
* **fun**   identifies a function.
* **url**   identifies a URL defined as `'http://...' `.

String's are not a type in funW@P; however a string can be used in the `println()` function` (e.g. println ("this is s string");).

##Declaration
A declaration in funW@P is done by means of the keyword **var**. 

 * ` var  v int; ` single declaration.

 * ` var  a, b,c int;` multiple declarations.


##Assignment/Assignement and Declaration 
The assignment is performed by as  ` a = 5 ; ` .

Is possible to perform a declaration with an assignemnt.  `var a int  = 5 ;`

##Structure of a program
A program in funW@P  is composed always from a **main** and possibly by some functions declaration.

 ```
fun test() fun(int)int{
 var tmp int = 0;
 return fun(x int) int{
   return tmp + x; 
   }
}

fun main(){
 var f fun = test();
 var read int = readln();
 println(f(read));
}
```



