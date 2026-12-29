## O que é ownership?

O _ownership_ é um conjunto de regras que determinam como um programa Rust
gerencia a memória. Todos os programas precisam gerenciar a maneira como usam a
memória do computador durante a execução. Algumas linguagens têm um coletor de
lixo que procura regularmente por memória que já não está em uso durante a
execução do programa. Em outras, o programador deve alocar e liberar a memória
explicitamente. O Rust usa uma terceira abordagem: a memória é gerenciada por
meio de um sistema de ownership com um conjunto de regras que o compilador
verifica. Se alguma dessas regras for violada, o programa não compilará. Nenhum
dos recursos de ownership tornará o programa mais lento durante a execução.

Como o ownership é um conceito novo para muitos programadores, leva algum tempo
para se acostumar com ele. A boa notícia é que, quanto mais experiência você
adquirir com o Rust e as regras do sistema de ownership, mais fácil será
desenvolver naturalmente código seguro e eficiente. Continue praticando!

Quando entender o ownership, você terá uma base sólida para compreender os
recursos que tornam o Rust único. Neste capítulo, você aprenderá sobre ownership
trabalhando com alguns exemplos que se concentram em uma estrutura de dados
muito comum: as strings.

> ### The Stack and the Heap
>
> Muitas linguagens de programação não exigem que você pense na pilha e no heap
> com muita frequência. Mas, em uma linguagem de programação de sistemas como o
> Rust, o fato de um valor estar na pilha ou no heap afeta o comportamento da
> linguagem e os motivos pelos quais você precisa tomar certas decisões. Mais
> adiante neste capítulo, descreveremos alguns aspectos do ownership em relação
> à pilha e ao heap, por isso vamos começar com uma breve explicação.
>
> Tanto a pilha quanto o heap são partes da memória disponíveis para uso pelo
> código em tempo de execução, mas são estruturados de maneiras diferentes. A
> pilha armazena os valores na ordem em que os recebe e os remove na ordem
> inversa. Isso é conhecido como _último a entrar, primeiro a sair (LIFO)_.
> Imagine uma pilha de pratos: quando você acrescenta mais pratos, coloca-os no
> topo da pilha e, quando precisa de um prato, retira um do topo. Adicionar ou
> retirar pratos do meio ou da base da pilha não funcionaria tão bem! Chamamos a
> operação de adicionar dados de _empilhar_ e a de remover dados de
> _desempilhar_. Todos os dados armazenados na pilha devem ter um tamanho fixo e
> conhecido. Dados cujo tamanho é desconhecido em tempo de compilação ou pode
> mudar devem ser armazenados no heap.
>
> O heap é menos organizado: quando você coloca dados no heap, solicita uma
> determinada quantidade de espaço. O alocador de memória encontra no heap um
> local vazio de tamanho suficiente, marca-o como em uso e retorna um
> _ponteiro_, que é o endereço desse local. Esse processo é chamado de _alocação
> no heap_ e, às vezes, simplesmente de _alocação_ (empilhar valores não é
> considerado alocação). Como o ponteiro para o heap tem tamanho fixo e
> conhecido, você pode armazená-lo na pilha, mas, quando quiser os dados em si,
> precisará seguir o ponteiro. Imagine que você vai se sentar em um restaurante.
> Ao entrar, você informa o número de pessoas do grupo, e quem recebe vocês
> encontra uma mesa vazia que acomode todos e os conduz até lá. Se alguém do
> grupo chegar mais tarde, poderá perguntar em que mesa vocês se sentaram para
> encontrá-los.
>
> Empilhar dados é mais rápido que alocar memória no heap porque o alocador
> nunca precisa procurar um local para armazenar novos dados. Esse local está
> sempre no topo da pilha. Em comparação, alocar espaço no heap exige mais
> trabalho porque o alocador precisa primeiro encontrar um espaço de tamanho
> suficiente para os dados e depois atualizar seus registros para se preparar
> para a próxima alocação.
>
> Acessar dados no heap geralmente é mais lento do que acessar dados na pilha
> porque é preciso seguir um ponteiro para chegar até eles. Os processadores
> modernos são mais rápidos quando fazem menos saltos na memória. Continuando a
> analogia, pense em um garçom que anota os pedidos de muitas mesas em um
> restaurante. É mais eficiente anotar todos os pedidos de uma mesa antes de
> passar para a próxima. Anotar um pedido da mesa A, depois um da mesa B, em
> seguida outro da mesa A e depois mais um da mesa B seria um processo muito
> mais lento. Da mesma forma, um processador geralmente consegue fazer seu
> trabalho melhor quando opera sobre dados próximos uns dos outros (como na
> pilha) do que quando estão mais distantes (como pode ocorrer no heap).
>
> Quando o código chama uma função, os valores passados para ela (possivelmente
> incluindo ponteiros para dados no heap) e suas variáveis locais são
> empilhados. Quando a função termina, esses valores são desempilhados.
>
> Acompanhar quais partes do código estão usando quais dados no heap, minimizar
> a quantidade de dados duplicados no heap e liberar os dados não utilizados no
> heap para que não falte espaço são problemas que o ownership resolve. Quando
> entender o ownership, você não precisará pensar na pilha e no heap com muita
> frequência. Mas saber que o principal objetivo do ownership é gerenciar os
> dados no heap pode ajudar a explicar por que ele funciona dessa maneira.

### Regras de ownership

Primeiro, vamos conhecer as regras de ownership. Tenha essas regras em mente à
medida que avançarmos pelos exemplos que as ilustram:

- Cada valor em Rust tem um _proprietário_.
- Só pode haver um proprietário de cada vez.
- Quando o proprietário sair de escopo, o valor será descartado.

### Escopo de variáveis

Agora que já vimos a sintaxe básica do Rust, não incluiremos todo o código
`fn main() {` nos exemplos. Portanto, se estiver acompanhando a prática,
lembre-se de colocar manualmente os exemplos a seguir dentro de uma função
`main`. Com isso, nossos exemplos serão um pouco mais concisos, permitindo que
nos concentremos nos detalhes em questão em vez de no código repetitivo de
preparação.

Como primeiro exemplo de ownership, examinaremos o escopo de algumas variáveis.
Um _escopo_ é a região de um programa em que um item é válido. Considere a
seguinte variável:

```rust
let s = "hello";
```

A variável `s` faz referência a um literal de string, em que o valor da string
está escrito diretamente no texto do programa. A variável é válida desde o ponto
em que é declarada até o fim do escopo atual. A Listagem 4-1 mostra um programa
com comentários que indicam onde a variável `s` seria válida.

<Listing number="4-1" caption="Uma variável e o escopo em que ela é válida">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-01/src/main.rs:here}}
```

</Listing>

Em outras palavras, há dois momentos importantes aqui:

- Quando `s` _entra_ em escopo, ela é válida.
- Ela permanece válida até _sair_ de escopo.

Até aqui, a relação entre os escopos e os momentos em que as variáveis são
válidas é semelhante à de outras linguagens de programação. Agora vamos ampliar
esse entendimento com a apresentação do tipo `String`.

### O tipo `String`

Para ilustrar as regras de ownership, precisamos de um tipo de dado mais
complexo do que os que vimos na seção [“Tipos de
dados”][data-types]<!-- ignore --> do Capítulo 3. Os tipos vistos anteriormente
têm tamanho conhecido, podem ser armazenados na pilha e retirados dela quando
seu escopo termina e podem ser copiados de forma rápida e trivial para criar uma
instância nova e independente caso outra parte do código precise usar o mesmo
valor em um escopo diferente. Mas queremos examinar dados armazenados no heap e
explorar como o Rust sabe quando liberar esses dados, e o tipo `String` é um
ótimo exemplo.

Vamos nos concentrar nos aspectos de `String` relacionados ao ownership. Esses
aspectos também se aplicam a outros tipos de dados complexos, sejam eles
fornecidos pela biblioteca padrão ou criados por você. Discutiremos os aspectos
de `String` que não se relacionam ao ownership no [Capítulo
8][ch8]<!-- ignore -->.

Já vimos os literais de string, em que o valor de uma string é escrito
diretamente no programa. Os literais de string são convenientes, mas não são
adequados para todas as situações em que podemos querer usar texto. Um dos
motivos é que são imutáveis. Outro é que nem sempre é possível conhecer o valor
de uma string quando escrevemos o código: por exemplo, e se quisermos receber e
armazenar a entrada do usuário? É para essas situações que o Rust tem o tipo
`String`. Esse tipo gerencia dados alocados no heap e, por isso, é capaz de
armazenar uma quantidade de texto que desconhecemos em tempo de compilação. Você
pode criar uma `String` a partir de um literal de string usando a função `from`,
assim:

```rust
let s = String::from("hello");
```

O operador de dois-pontos duplos `::` permite colocar essa função `from`
específica no espaço de nomes do tipo `String` em vez de usar um nome como
`string_from`. Discutiremos essa sintaxe mais a fundo na seção
[“Métodos”][methods]<!--
ignore --> do Capítulo 5 e quando falarmos sobre espaços de nomes com módulos em
[“Caminhos para fazer referência a um item na árvore de
módulos”][paths-module-tree]<!-- ignore --> no Capítulo 7.

Esse tipo de string _pode_ ser alterado:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-01-can-mutate-string/src/main.rs:here}}
```

Então, qual é a diferença aqui? Por que podemos alterar uma `String`, mas não os
literais? A diferença está na maneira como esses dois tipos lidam com a memória.

### Memória e alocação

No caso de um literal de string, conhecemos o conteúdo em tempo de compilação,
por isso o texto é incorporado diretamente ao executável final. É por isso que
os literais de string são rápidos e eficientes. Mas essas propriedades decorrem
exclusivamente da imutabilidade do literal de string. Infelizmente, não podemos
colocar no binário um bloco de memória para cada trecho de texto cujo tamanho
seja desconhecido em tempo de compilação e possa mudar durante a execução do
programa.

Com o tipo `String`, para dar suporte a um trecho de texto mutável que pode
crescer, precisamos alocar no heap uma quantidade de memória desconhecida em
tempo de compilação para armazenar o conteúdo. Isso significa que:

- É preciso solicitar a memória ao alocador de memória em tempo de execução.
- Precisamos de uma maneira de devolver essa memória ao alocador quando
  terminarmos de usar nossa `String`.

Nós cuidamos da primeira parte: quando chamamos `String::from`, sua
implementação solicita a memória de que precisa. Isso é praticamente universal
nas linguagens de programação.

No entanto, a segunda parte é diferente. Em linguagens com um _coletor de lixo
(GC)_, o GC monitora e libera a memória que já não está em uso, e não precisamos
pensar nisso. Na maioria das linguagens sem GC, cabe a nós identificar quando a
memória já não está em uso e chamar o código que a libera explicitamente, assim
como fizemos para solicitá-la. Historicamente, fazer isso da maneira correta tem
sido um problema difícil de programação. Se nos esquecermos, desperdiçaremos
memória. Se o fizermos cedo demais, teremos uma variável inválida. Se o fizermos
duas vezes, isso também será um erro. Precisamos associar exatamente um
`allocate` a exatamente um `free`.

O Rust segue outro caminho: a memória é devolvida automaticamente assim que a
variável que a possui sai de escopo. Veja uma versão do exemplo de escopo da
Listagem 4-1 que usa uma `String` em vez de um literal de string:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-02-string-scope/src/main.rs:here}}
```

Há um momento natural para devolver ao alocador a memória de que nossa `String`
precisa: quando `s` sai de escopo. Quando uma variável sai de escopo, o Rust
chama uma função especial para nós. Essa função se chama `drop`, e é nela que o
autor de `String` pode colocar o código que devolve a memória. O Rust chama
`drop` automaticamente na chave de fechamento.

> Note: Em C++, esse padrão de liberar recursos ao fim do tempo de vida de um
> item às vezes é chamado de _Resource Acquisition Is Initialization
> (RAII)_. A função `drop` do Rust será familiar para você se já tiver
> usado padrões de RAII.

Esse padrão tem um impacto profundo na maneira de escrever código Rust. Pode
parecer simples agora, mas o comportamento do código pode ser inesperado em
situações mais complicadas, quando queremos que várias variáveis usem os dados
que alocamos no heap. Vamos explorar agora algumas dessas situações.

<!-- Old headings. Do not remove or links may break. -->

<a id="ways-variables-and-data-interact-move"></a>

#### Variables and Data Interacting with Move

Em Rust, várias variáveis podem interagir com os mesmos dados de maneiras
diferentes. A Listagem 4-2 mostra um exemplo com um inteiro.

<Listing number="4-2" caption="Atribuição do valor inteiro da variável `x` a `y`">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-02/src/main.rs:here}}
```

</Listing>

Provavelmente conseguimos adivinhar o que esse código faz: “Vincule o valor `5`
a `x`. Depois, faça uma cópia do valor de `x` e vincule-a a `y`.” Agora temos
duas variáveis, `x` e `y`, e ambas valem `5`. É isso mesmo que acontece, pois os
inteiros são valores simples de tamanho fixo e conhecido, e esses dois valores
`5` são colocados na pilha.

Agora vamos examinar a versão com `String`:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-03-string-move/src/main.rs:here}}
```

Parece muito semelhante, então poderíamos supor que funcionaria da mesma
maneira, ou seja, que a segunda linha faria uma cópia do valor de `s1` e a
vincularia a `s2`. Mas não é bem isso que acontece.

Observe a Figura 4-1 para ver o que acontece internamente com uma `String`. Uma
`String` é composta de três partes, mostradas à esquerda: um ponteiro para a
memória que armazena o conteúdo da string, um comprimento e uma capacidade. Esse
conjunto de dados fica armazenado na pilha. À direita está a memória no heap que
armazena o conteúdo.

<img alt="Duas tabelas: a primeira contém a representação de s1 na pilha, composta de seu
comprimento (5), sua capacidade (5) e um ponteiro para o primeiro valor da
segunda tabela. A segunda tabela contém a representação dos dados da string no
heap, byte a byte." src="img/trpl04-01.svg" class="center"
style="width: 50%;" />

<span class="caption">Figura 4-1: Representação na memória de uma `String` que contém o valor
`"hello"` e está vinculada a `s1`</span>

O comprimento é a quantidade de memória, em bytes, que o conteúdo da `String`
está usando no momento. A capacidade é a quantidade total de memória, em bytes,
que a `String` recebeu do alocador. A diferença entre comprimento e capacidade é
importante, mas não neste contexto, por isso, por enquanto, podemos ignorar a
capacidade.

Quando atribuímos `s1` a `s2`, os dados da `String` são copiados, ou seja,
copiamos o ponteiro, o comprimento e a capacidade que estão na pilha. Não
copiamos os dados no heap aos quais o ponteiro se refere. Em outras palavras, a
representação dos dados na memória é como a da Figura 4-2.

<img alt="Três tabelas: as tabelas s1 e s2 representam as respectivas strings na pilha, e
ambas apontam para os mesmos dados da string no heap."
src="img/trpl04-02.svg" class="center" style="width: 50%;" />

<span class="caption">Figura 4-2: Representação na memória da variável `s2`, que tem uma cópia do
ponteiro, do comprimento e da capacidade de `s1`</span>

A representação _não_ é como a da Figura 4-3, que mostra como ficaria a memória
se o Rust copiasse também os dados do heap. Se o Rust fizesse isso, a operação
`s2 = s1` poderia ter um custo muito alto em termos de desempenho em tempo de
execução se o volume de dados no heap fosse grande.

<img alt="Quatro tabelas: duas tabelas representam os dados de s1 e s2 na pilha e cada uma
aponta para sua própria cópia dos dados da string no heap."
src="img/trpl04-03.svg" class="center" style="width: 50%;" />

<span class="caption">Figura 4-3: Outra possibilidade do que `s2 = s1` poderia fazer se o Rust
copiasse também os dados do heap</span>

Anteriormente, dissemos que, quando uma variável sai de escopo, o Rust chama
automaticamente a função `drop` e libera a memória dessa variável no heap. Mas a
Figura 4-2 mostra os dois ponteiros de dados apontando para o mesmo local. Isso
é um problema: quando `s2` e `s1` saírem de escopo, ambas tentarão liberar a
mesma memória. Isso é conhecido como erro de _liberação dupla_ e é um dos erros
de segurança de memória que mencionamos anteriormente. Liberar a memória duas
vezes pode causar corrupção de memória, que, por sua vez, pode levar a
vulnerabilidades de segurança.

Para garantir a segurança de memória, depois da linha `let s2 = s1;`, o Rust
considera que `s1` já não é válida. Portanto, o Rust não precisa liberar nada
quando `s1` sai de escopo. Veja o que acontece quando você tenta usar `s1` após
a criação de `s2`. Não vai funcionar:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-04-cant-use-after-move/src/main.rs:here}}
```

Você receberá um erro como este porque o Rust impede o uso da referência
invalidada:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-04-cant-use-after-move/output.txt}}
```

Se já ouviu os termos _cópia superficial_ e _cópia profunda_ ao trabalhar com
outras linguagens, o conceito de copiar o ponteiro, o comprimento e a capacidade
sem copiar os dados provavelmente lhe parece uma cópia superficial. Mas, como o
Rust também invalida a primeira variável, essa operação é conhecida como
_movimentação_ em vez de cópia superficial. Neste exemplo, diríamos que `s1` foi
_movida_ para `s2`. Assim, o que realmente acontece é o que mostra a Figura 4-4.

<img alt="Três tabelas: as tabelas s1 e s2 representam as respectivas strings na pilha, e
ambas apontam para os mesmos dados da string no heap. A tabela s1 está em cinza
porque s1 já não é válida. Somente s2 pode ser usada para acessar os dados no
heap." src="img/trpl04-04.svg" class="center" style="width:
50%;" />

<span class="caption">Figura 4-4: Representação na memória após a invalidação de `s1`</span>

Isso resolve nosso problema! Como apenas `s2` é válida, quando ela sair de
escopo, somente ela liberará a memória, e pronto.

Além disso, há uma decisão de projeto implícita nisso: o Rust nunca criará
automaticamente cópias “profundas” dos dados. Portanto, podemos presumir que
qualquer cópia _automática_ tenha baixo custo em termos de desempenho em tempo
de execução.

#### Escopo e atribuição

O inverso também é verdadeiro para a relação entre escopo, ownership e liberação
de memória pela função `drop`. Quando você atribui um valor inteiramente novo a
uma variável existente, o Rust chama `drop` e libera imediatamente a memória do
valor original. Considere, por exemplo, este código:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-04b-replacement-drop/src/main.rs:here}}
```

Inicialmente, declaramos uma variável `s` e a vinculamos a uma `String` com o
valor `"hello"`. Em seguida, criamos imediatamente uma nova `String` com o valor
`"ahoy"` e a atribuímos a `s`. A essa altura, nada mais faz referência ao valor
original no heap. A Figura 4-5 ilustra como estão agora os dados na pilha e no
heap:

<img alt="Uma tabela que representa o valor da string na pilha e aponta para o segundo
conjunto de dados de string (ahoy) no heap, com os dados originais da string
(hello) em cinza porque já não podem ser acessados."
src="img/trpl04-05.svg" class="center" style="width: 50%;" />

<span class="caption">Figura 4-5: Representação na memória após a substituição integral do valor
inicial</span>

Assim, a string original sai de escopo imediatamente. O Rust executará a função
`drop` sobre ela, e sua memória será liberada na mesma hora. Quando imprimirmos
o valor no final, ele será `"ahoy, world!"`.

<!-- Old headings. Do not remove or links may break. -->

<a id="ways-variables-and-data-interact-clone"></a>

#### Variables and Data Interacting with Clone

Se _realmente_ quisermos fazer uma cópia profunda dos dados da `String` no heap,
e não apenas dos dados na pilha, podemos usar um método comum chamado `clone`.
Discutiremos a sintaxe dos métodos no Capítulo 5, mas, como os métodos são um
recurso comum em muitas linguagens de programação, você provavelmente já os viu
antes.

Veja um exemplo do método `clone` em ação:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-05-clone/src/main.rs:here}}
```

Isso funciona perfeitamente e produz de forma explícita o comportamento mostrado
na Figura 4-3, em que os dados do heap _de fato_ são copiados.

Quando vê uma chamada a `clone`, você sabe que algum código arbitrário está
sendo executado e que esse código pode ter um custo alto. É um indicador visual
de que algo diferente está acontecendo.

#### Stack-Only Data: Copy

Há outro detalhe sobre o qual ainda não falamos. Este código que usa inteiros,
parte do qual foi mostrada na Listagem 4-2, funciona e é válido:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-06-copy/src/main.rs:here}}
```

Mas esse código parece contradizer o que acabamos de aprender: não temos uma
chamada a `clone`, mas `x` continua válida e não foi movida para `y`.

Isso ocorre porque tipos como os inteiros, cujo tamanho é conhecido em tempo de
compilação, são armazenados inteiramente na pilha, por isso é rápido fazer
cópias dos valores em si. Isso significa que não há motivo para impedir que `x`
continue válida depois de criarmos a variável `y`. Em outras palavras, aqui não
há diferença entre uma cópia profunda e uma superficial, de modo que chamar
`clone` não faria nada diferente da cópia superficial habitual, e podemos omitir
essa chamada.

O Rust tem uma anotação especial chamada trait `Copy`, que podemos aplicar a
tipos armazenados na pilha, como os inteiros (falaremos mais sobre traits no
[Capítulo 10][traits]<!-- ignore -->). Se um tipo implementa a trait `Copy`, as
variáveis desse tipo são copiadas de forma trivial em vez de serem movidas, de
modo que continuam válidas após a atribuição a outra variável.

O Rust não nos permite anotar um tipo com `Copy` se o tipo ou qualquer uma de
suas partes implementar a trait `Drop`. Se o tipo exigir que algo especial
aconteça quando o valor sair de escopo e adicionarmos a anotação `Copy` a esse
tipo, receberemos um erro em tempo de compilação. Para saber como adicionar a
anotação `Copy` ao seu tipo para implementar a trait, consulte [“Traits
deriváveis”][derivable-traits]<!-- ignore --> no Apêndice C.

Então, quais tipos implementam a trait `Copy`? Você pode consultar a
documentação do tipo em questão para ter certeza, mas, como regra geral,
qualquer grupo de valores escalares simples pode implementar `Copy`, e nada que
exija alocação ou seja alguma forma de recurso pode implementar `Copy`. Veja
alguns dos tipos que implementam `Copy`:

- Todos os tipos inteiros, como `u32`.
- O tipo booleano, `bool`, com os valores `true` e `false`.
- Todos os tipos de ponto flutuante, como `f64`.
- O tipo caractere, `char`.
- Tuplas, se contiverem apenas tipos que também implementam `Copy`. Por exemplo,
  `(i32, i32)` implementa `Copy`, mas `(i32, String)` não.

### Ownership e funções

O mecanismo de passagem de um valor para uma função é semelhante ao de
atribuição de um valor a uma variável. Passar uma variável para uma função
moverá ou copiará o valor, assim como ocorre na atribuição. A Listagem 4-3
apresenta um exemplo com algumas anotações que mostram onde as variáveis entram
e saem de escopo.

<Listing number="4-3" file-name="src/main.rs" caption="Funções com anotações sobre ownership e escopo">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-03/src/main.rs}}
```

</Listing>

Se tentássemos usar `s` após a chamada a `takes_ownership`, o Rust geraria um
erro em tempo de compilação. Essas verificações estáticas nos protegem de
enganos. Experimente adicionar a `main` um código que use `s` e `x` para ver
onde você pode usá-las e onde as regras de ownership impedem seu uso.

### Valores de retorno e escopo

O retorno de valores também pode transferir o ownership. A Listagem 4-4 mostra
um exemplo de função que retorna um valor, com anotações semelhantes às da
Listagem 4-3.

<Listing number="4-4" file-name="src/main.rs" caption="Transferência de ownership de valores de retorno">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-04/src/main.rs}}
```

</Listing>

O ownership de uma variável segue sempre o mesmo padrão: atribuir um valor a
outra variável move esse valor. Quando uma variável que inclui dados no heap sai
de escopo, o valor é liberado por `drop`, a menos que o ownership dos dados
tenha sido transferido para outra variável.

Embora isso funcione, assumir o ownership e depois devolvê-lo a cada função é um
pouco tedioso. E se quisermos permitir que uma função use um valor sem assumir
seu ownership? É bem incômodo ter de devolver tudo o que passamos à função se
quisermos usar esses valores novamente, além de quaisquer dados resultantes do
corpo da função que também queiramos retornar.

O Rust permite retornar vários valores usando uma tupla, como mostra a Listagem
4-5.

<Listing number="4-5" file-name="src/main.rs" caption="Devolução do ownership dos parâmetros">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-05/src/main.rs}}
```

</Listing>

Mas isso exige muita formalidade e dá muito trabalho para um conceito que
deveria ser comum. Para nossa sorte, o Rust tem um recurso para usar um valor
sem transferir o ownership: as referências.

[data-types]: ch03-02-data-types.html#data-types
[ch8]: ch08-02-strings.html
[traits]: ch10-02-traits.html
[derivable-traits]: appendix-03-derivable-traits.html
[methods]: ch05-03-method-syntax.html#methods
[paths-module-tree]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
