A função `scanf()` em C é usado para ler valores do teclado. Essa função recebe como primeiro parâmetro um [especificador de formato](https://github.com/andrewhermelino/aprendendo-c/wiki/printf()#outros-especificadores-de-formato-em-c), e o segundo parâmetro é o **endereço de memória** da variável que será alimentada.
Para passar o endereço de memória de uma variável basta passar essa variável junto com o operador `&`.
```c
int idade;
printf("Digite sua idade: ");
scanf("%d", &idade);
printf("Sua idade é %d!", idade);
```
Note como o `%d` serve para definir o tipo da entrada esperado como um inteiro.

Dependendo do tipo de valor que você espera, deve usar o especificador de formato adequado
```c
float peso;
printf("Digite seu peso: ");
scanf("%f", &peso);
printf("Seu peso é %d!", peso);
```
