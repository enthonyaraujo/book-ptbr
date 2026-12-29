## Control Flow

A possibilidade de executar um trecho de código dependendo de uma condição ser
`true` e a de executar um trecho de código repetidamente enquanto uma condição
for `true` são elementos fundamentais da maioria das linguagens de programação.
As construções mais comuns que permitem controlar o fluxo de execução do código
Rust são as expressões `if` e os laços.

### Expressões `if`

Uma expressão `if` permite criar ramificações no código de acordo com condições.
Você fornece uma condição e então declara: “Se essa condição for satisfeita,
execute este bloco de código. Se a condição não for satisfeita, não execute este
bloco de código.”

Crie um projeto chamado _branches_ no diretório _projects_ para explorar a
expressão `if`. No arquivo _src/main.rs_, digite o seguinte:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/src/main.rs}}
```

Todas as expressões `if` começam com a palavra-chave `if`, seguida de uma
condição. Neste caso, a condição verifica se a variável `number` tem um valor
menor que 5. Colocamos o bloco de código a executar se a condição for `true`
logo depois da condição, entre chaves. Os blocos de código associados às
condições nas expressões `if` às vezes são chamados de _braços_, assim como os
braços das expressões `match` que discutimos na seção [“Comparação do palpite
com o número secreto”][comparing-the-guess-to-the-secret-number]<!--
ignore --> do Capítulo 2.

Se quisermos, também podemos incluir uma expressão `else`, como optamos por
fazer aqui, para dar ao programa um bloco de código alternativo a executar caso
o resultado da condição seja `false`. Se você não fornecer uma expressão `else`
e a condição for `false`, o programa simplesmente pulará o bloco `if` e passará
para o próximo trecho de código.

Experimente executar esse código. Você deverá ver a seguinte saída:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/output.txt}}
```

Vamos experimentar mudar o valor de `number` para um valor que torne a condição
`false` e ver o que acontece:

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/src/main.rs:here}}
```

Execute o programa novamente e observe a saída:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/output.txt}}
```

Também vale observar que a condição nesse código _precisa_ ser um `bool`. Se a
condição não for um `bool`, receberemos um erro. Por exemplo, experimente
executar o código a seguir:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/src/main.rs}}
```

Desta vez, a condição do `if` resulta no valor `3`, e o Rust gera um erro:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/output.txt}}
```

O erro indica que o Rust esperava um `bool`, mas recebeu um inteiro. Ao
contrário de linguagens como Ruby e JavaScript, o Rust não tentará converter
automaticamente tipos não booleanos em um booleano. Você precisa ser explícito e
sempre fornecer ao `if` um booleano como condição. Se quisermos que o bloco de
código do `if` seja executado apenas quando um número for diferente de `0`, por
exemplo, podemos mudar a expressão `if` para a seguinte:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-29-if-not-equal-0/src/main.rs}}
```

A execução desse código imprimirá `number was something other than zero`.

#### Tratamento de várias condições com `else if`

Você pode usar várias condições combinando `if` e `else` em uma expressão
`else if`. Por exemplo:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/src/main.rs}}
```

Este programa pode seguir quatro caminhos possíveis. Depois de executá-lo, você
deverá ver a seguinte saída:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/output.txt}}
```

Ao ser executado, esse programa verifica cada expressão `if` na ordem em que
aparece e executa o primeiro corpo cuja condição resulta em `true`. Observe que,
embora 6 seja divisível por 2, não vemos a saída `number is divisible by 2` nem
o texto `number is not divisible by 4, 3, or 2` do bloco `else`. Isso acontece
porque o Rust executa apenas o bloco da primeira condição `true` e, assim que
encontra uma, nem sequer verifica as demais.

Usar expressões `else if` demais pode deixar o código confuso, por isso, se
houver mais de uma, talvez valha a pena refatorar o código. O Capítulo 6
descreve uma poderosa construção de ramificação do Rust chamada `match` para
esses casos.

#### Uso de `if` em uma instrução `let`

Como `if` é uma expressão, podemos usá-la do lado direito de uma instrução `let`
para atribuir o resultado a uma variável, como na Listagem 3-2.

<Listing number="3-2" file-name="src/main.rs" caption="Atribuição do resultado de uma expressão `if` a uma variável">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-02/src/main.rs}}
```

</Listing>

A variável `number` será vinculada a um valor com base no resultado da expressão
`if`. Execute este código para ver o que acontece:

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-02/output.txt}}
```

Lembre-se de que o valor de um bloco de código é o de sua última expressão e de
que os números por si sós também são expressões. Neste caso, o valor da
expressão `if` inteira depende de qual bloco de código é executado. Isso
significa que os possíveis valores resultantes de cada braço do `if` devem ser
do mesmo tipo. Na Listagem 3-2, tanto o resultado do braço `if` quanto o do
braço `else` eram inteiros `i32`. Se os tipos forem incompatíveis, como no
exemplo a seguir, receberemos um erro:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-31-arms-must-return-same-type/src/main.rs}}
```

Ao tentarmos compilar esse código, receberemos um erro. Os braços `if` e `else`
têm valores de tipos incompatíveis, e o Rust indica exatamente onde encontrar o
problema no programa:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-31-arms-must-return-same-type/output.txt}}
```

A expressão no bloco `if` resulta em um inteiro, e a expressão no bloco `else`
resulta em uma string. Isso não funcionará porque as variáveis devem ter um
único tipo, e o Rust precisa saber com certeza, em tempo de compilação, qual é o
tipo da variável `number`. Conhecer o tipo de `number` permite ao compilador
verificar se o tipo é válido em todos os lugares em que usamos `number`. O Rust
não conseguiria fazer isso se o tipo de `number` só fosse determinado em tempo
de execução. O compilador seria mais complexo e ofereceria menos garantias sobre
o código se tivesse de acompanhar vários tipos hipotéticos para cada variável.

### Repetição com laços

Muitas vezes é útil executar um bloco de código mais de uma vez. Para essa
tarefa, o Rust oferece vários _laços_, que executam o código dentro do corpo do
laço até o fim e então recomeçam imediatamente do início. Para experimentar os
laços, vamos criar um projeto chamado _loops_.

O Rust tem três tipos de laços: `loop`, `while` e `for`. Vamos experimentar cada
um deles.

#### Repetição de código com `loop`

A palavra-chave `loop` instrui o Rust a executar um bloco de código
repetidamente, para sempre ou até que você diga explicitamente que ele deve
parar.

Como exemplo, altere o arquivo _src/main.rs_ no diretório _loops_ para que fique
assim:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-loop/src/main.rs}}
```

Ao executarmos esse programa, veremos `again!` impresso continuamente, repetidas
vezes, até interrompermos o programa manualmente. A maioria dos terminais aceita
o atalho de teclado <kbd>ctrl</kbd>-<kbd>C</kbd> para interromper um programa
preso em um laço contínuo. Experimente:

<!-- manual-regeneration
cd listings/ch03-common-programming-concepts/no-listing-32-loop
cargo run
CTRL-C
-->

```console
$ cargo run
   Compiling loops v0.1.0 (file:///projects/loops)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.08s
     Running `target/debug/loops`
again!
again!
again!
again!
^Cagain!
```

O símbolo `^C` representa o ponto em que você pressionou
<kbd>ctrl</kbd>-<kbd>C</kbd>.

Talvez você veja a palavra `again!` impressa depois de `^C`, ou talvez não,
dependendo de onde o código estava no laço quando recebeu o sinal de
interrupção.

Felizmente, o Rust também oferece uma forma de sair de um laço por meio de
código. Você pode colocar a palavra-chave `break` dentro do laço para indicar ao
programa quando parar de executá-lo. Lembre-se de que fizemos isso no jogo de
adivinhação, na seção [“Saída após um palpite
correto”][quitting-after-a-correct-guess]<!-- ignore
--> do Capítulo 2, para encerrar o programa quando o usuário vencesse o jogo ao
acertar o número.

Também usamos `continue` no jogo de adivinhação, que, dentro de um laço, instrui
o programa a pular todo o código restante na iteração atual do laço e passar à
próxima iteração.

#### Retorno de valores em laços

Um dos usos de um `loop` é tentar novamente uma operação que você sabe que pode
falhar, como verificar se uma thread concluiu seu trabalho. Talvez você também
precise passar o resultado dessa operação para fora do laço, para o restante do
código. Para isso, pode acrescentar o valor que deseja retornar depois da
expressão `break` usada para interromper o laço. Esse valor será retornado pelo
laço para que você possa usá-lo, como mostramos aqui:

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-33-return-value-from-loop/src/main.rs}}
```

Antes do laço, declaramos uma variável chamada `counter` e a inicializamos com
`0`. Depois, declaramos uma variável chamada `result` para armazenar o valor
retornado pelo laço. A cada iteração do laço, somamos `1` à variável `counter` e
então verificamos se `counter` é igual a `10`. Quando é, usamos a palavra-chave
`break` com o valor `counter * 2`. Depois do laço, usamos um ponto e vírgula
para encerrar a instrução que atribui o valor a `result`. Por fim, imprimimos o
valor de `result`, que neste caso é `20`.

Você também pode usar `return` de dentro de um laço. Enquanto `break` sai apenas
do laço atual, `return` sempre sai da função atual.

<!-- Old headings. Do not remove or links may break. -->
<a id="loop-labels-to-disambiguate-between-multiple-loops"></a>

#### Como eliminar ambiguidades com rótulos de laços

Se houver laços dentro de outros laços, `break` e `continue` se aplicam ao laço
mais interno naquele ponto. Se quiser, você pode especificar um _rótulo de laço_
em um laço e depois usá-lo com `break` ou `continue` para indicar que essas
palavras-chave se aplicam ao laço rotulado em vez de ao laço mais interno. Os
rótulos de laços devem começar com uma aspa simples. Veja um exemplo com dois
laços aninhados:

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/src/main.rs}}
```

O laço externo tem o rótulo `'counting_up` e contará de 0 a 2 em ordem
crescente. O laço interno sem rótulo conta de 10 a 9 em ordem decrescente. O
primeiro `break`, que não especifica um rótulo, sairá apenas do laço interno. A
instrução `break
'counting_up;` sairá do laço externo. Esse código imprime:

```console
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/output.txt}}
```

<!-- Old headings. Do not remove or links may break. -->
<a id="conditional-loops-with-while"></a>

#### Simplificação de laços condicionais com while

Muitas vezes, um programa precisa avaliar uma condição dentro de um laço.
Enquanto a condição for `true`, o laço é executado. Quando a condição deixa de
ser `true`, o programa chama `break`, interrompendo o laço. É possível
implementar esse comportamento com uma combinação de `loop`, `if`, `else` e
`break`. Se quiser, experimente fazer isso agora em um programa. No entanto,
esse padrão é tão comum que o Rust tem uma construção nativa da linguagem para
ele, chamada de laço `while`. Na Listagem 3-3, usamos `while` para repetir um
trecho do programa três vezes, fazendo uma contagem regressiva a cada iteração,
e então, depois do laço, imprimir uma mensagem e sair.

<Listing number="3-3" file-name="src/main.rs" caption="Uso de um laço `while` para executar código enquanto uma condição resultar em `true`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-03/src/main.rs}}
```

</Listing>

Essa construção elimina muitos níveis de aninhamento que seriam necessários se
você usasse `loop`, `if`, `else` e `break`, e é mais clara. Enquanto uma
condição resultar em `true`, o código é executado. Caso contrário, o programa
sai do laço.

#### Looping Through a Collection with `for`

Você pode optar por usar a construção `while` para percorrer os elementos de uma
coleção, como um array. Por exemplo, o laço da Listagem 3-4 imprime cada
elemento do array `a`.

<Listing number="3-4" file-name="src/main.rs" caption="Como percorrer cada elemento de uma coleção com um laço `while`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-04/src/main.rs}}
```

</Listing>

Aqui, o código percorre os elementos do array em ordem crescente. Começa no
índice `0` e repete o laço até chegar ao índice final do array (ou seja, quando
`index < 5` deixa de ser `true`). A execução desse código imprimirá todos os
elementos do array:

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-04/output.txt}}
```

Os cinco valores do array aparecem no terminal, como esperado. Embora `index`
chegue ao valor `5` em algum momento, o laço para de executar antes de tentar
obter um sexto valor do array.

No entanto, essa abordagem está sujeita a erros. Podemos fazer o programa entrar
em pânico se o valor do índice ou a condição de teste estiver incorreto. Por
exemplo, se você alterasse a definição do array `a` para ter quatro elementos,
mas se esquecesse de atualizar a condição para `while index < 4`, o código
entraria em pânico. Essa abordagem também é lenta, pois o compilador adiciona
código que, em tempo de execução, verifica a cada iteração do laço a condição de
que o índice esteja dentro dos limites do array.

Como alternativa mais concisa, você pode usar um laço `for` e executar um trecho
de código para cada item de uma coleção. Um laço `for` se parece com o código da
Listagem 3-5.

<Listing number="3-5" file-name="src/main.rs" caption="Como percorrer cada elemento de uma coleção com um laço `for`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-05/src/main.rs}}
```

</Listing>

Ao executarmos esse código, veremos a mesma saída da Listagem 3-4. Mais
importante ainda, agora aumentamos a segurança do código e eliminamos a
possibilidade de erros decorrentes de ultrapassar o fim do array ou de não
avançar o suficiente e deixar de percorrer alguns itens. O código de máquina
gerado a partir de laços `for` também pode ser mais eficiente porque não é
preciso comparar o índice com o comprimento do array a cada iteração.

Com o laço `for`, se você alterasse o número de valores do array, não precisaria
se lembrar de mudar nenhum outro trecho do código, como teria de fazer com o
método usado na Listagem 3-4.

A segurança e a concisão dos laços `for` fazem deles a construção de repetição
mais usada em Rust. Mesmo em situações em que se quer executar um trecho de
código um determinado número de vezes, como no exemplo da contagem regressiva
com um laço `while` na Listagem 3-3, a maioria dos Rustaceans usaria um laço
`for`. Para isso, usariam um `Range`, fornecido pela biblioteca padrão, que gera
todos os números em sequência a partir de um número e termina antes de outro.

Veja como ficaria a contagem regressiva usando um laço `for` e outro método de
que ainda não falamos, `rev`, para inverter o intervalo:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-34-for-range/src/main.rs}}
```

Esse código ficou um pouco melhor, não acha?

## Resumo

Você conseguiu! Este foi um capítulo extenso: você aprendeu sobre variáveis,
tipos de dados escalares e compostos, funções, comentários, expressões `if` e
laços! Para praticar os conceitos discutidos neste capítulo, experimente criar
programas que realizem as seguintes tarefas:

- Converter temperaturas entre Fahrenheit e Celsius.
- Gerar o *n*-ésimo número de Fibonacci.
- Imprimir a letra da canção natalina “The Twelve Days of Christmas”,
  aproveitando as repetições da música.

Quando você estiver pronto para prosseguir, falaremos sobre um conceito do Rust
que _não_ costuma existir em outras linguagens de programação: ownership.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[quitting-after-a-correct-guess]: ch02-00-guessing-game-tutorial.html#quitting-after-a-correct-guess
