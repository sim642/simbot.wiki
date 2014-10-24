Helps to understand C/C++ type declarations using the Unix `cdecl` command.

Working with C types:
* `=cdecl int (*(*foo)(void ))[3]` - returns the type explanation `declare foo as pointer to function (void) returning pointer to array 3 of int`
* `=cdecl declare x as const pointer to const pointer to pointer to char` - returns the type declaration `char ** const * const x`
* `=cdecl cast bar into pointer to function(pointer to void, long double) returning char` - returns the type cast `(char (*)(void *, long double ))bar`

Working with C++ types:
* `=c++decl class Y *(X::*foo)(arg1, arg2)` - returns the type explanation `declare foo as pointer to member of class X function (arg1, arg2) returning pointer to class Y`
* `=c++decl declare x as reference to pointer to character` - returns the type declaration `char *&x`
