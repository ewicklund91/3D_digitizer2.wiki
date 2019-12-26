## #include  
https://www.arduino.cc/reference/en/language/structure/further-syntax/include/  
### Description  
#include is used to include outside libraries in your sketch. This gives the programmer access to a large group of standard C libraries (groups of pre-made functions), and also libraries written especially for Arduino.

The main reference page for AVR C libraries (AVR is a reference to the Atmel chips on which the Arduino is based) is here.

Note that #include, similar to #define, has no semicolon terminator, and the compiler will yield cryptic error messages if you add one.

## #define  
https://www.arduino.cc/reference/en/language/structure/further-syntax/define/  
### Description  
#define is a useful C++ component that allows the programmer to give a name to a constant value before the program is compiled. Defined constants in arduino don’t take up any program memory space on the chip. The compiler will replace references to these constants with the defined value at compile time.

This can have some unwanted side effects though, if for example, a constant name that had been #defined is included in some other constant or variable name. In that case the text would be replaced by the #defined number (or text).

In general, the const keyword is preferred for defining constants and should be used instead of #define.

## #void  
https://www.arduino.cc/reference/en/language/variables/data-types/void/  
### Description  
The void keyword is used only in function declarations. It indicates that the function is expected to return no information to the function from which it was called.