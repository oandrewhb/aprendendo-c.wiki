A linguagem C não possui o tipo primitivo `string`, no lugar disso você deve lidar com arrays de caracteres:

```c
char nome[50];

printf("Qual é o seu nome? ");
gets(nome);

printf("Olá %s! :D", nome);
```
Nesse exemplo só pode ser informado um nome de até *49* caracteres. O último caractere de uma string sempre será `\0`, que representa o término dela.

A função `gets()` é usada para ler uma string do teclado, apesar do seu uso não ser recomendado.