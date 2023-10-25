Tipo               | Quantidade de bits | Menor valor suportado | Maior valor suportado
-------------------|--------------------|-----------------------|----------------------
char               | 8                  | -128                  | 127
unsigned char      | 8                  | 0                     | 255
signed char        | 8                  | -128                  | 127
int                | 16                 | -32.768               | 32.767
unsigned int       | 16                 | 0                     | 65.535
signed int         | 16                 | -32.768               | 32.767
short int          | 16                 | -32.768               | 32.767
unsigned short int | 16                 | 0                     | 65.535
signed short int   | 16                 | -32.768               | 32.767
long int           | 32                 | -2.147.483.648        | 2.147.483.647
signed long int    | 32                 | -2.147.483.648        | 2.147.483.647
unsigned long int  | 32                 | 0                     | 4.294.967.295
float              | 32                 | 3,4E-38               | 3,4E+38
double             | 64                 | 1,7E308               | 1,7E+308
long double        | 80                 | 3,4E-4932             | 3,4E+4932

# Booleanos
A linguagem C por padrão não possui o tipo primitivo `boolean`. Para isso muitas vezes é usado o tipo int, sendo `1` == `true` e `0` == `false`.

Existe também a opção de importar a seguinte biblioteca:
```c
#include <stdbool.h>
```

Dessa forma os tipos booleanos são usados dessa forma:
```c
int main() {
  bool programarEhLegal = true;
  bool linguagemCEhFacil = false;
}
```