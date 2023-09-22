A função `sprintf()` é usado para converter valores de qualquer outro tipo para string. A forma de usar é basicamente a mesma da função [printf()](https://github.com/andrewhermelino/aprendendo-c/wiki/printf()), mas ao invés de retornar o valor no console, ele alimenta um array do tipo char com o resultado:

```c
char nomeFilme[60];
int quantidadeDalmatas = 101;
sprintf(nomeFilme, "%d Dálmatas", quantidadeDalmatas);
```
No exemplo acima, o valor de `nomeFilme` passa a ser "101 Dálmatas".

Agora compare com o uso da função `printf()`:
```c
char nomeFilme[60];
int quantidadeDalmatas = 101;
printf("%d Dálmatas", quantidadeDalmatas); // 101 Dálmatas
```
O resultado é exatamente o mesmo. A diferença é que o resultado é impresso no terminal ao invés de alimentar a variável `nomeFilme`.

Caso queira simplesmente converter o inteiro para string:
```c
char numString[60];
int numInt = 42;
sprintf(numString, "%d", numInt);
```