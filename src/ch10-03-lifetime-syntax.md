## Validating References with Lifetimes

Os lifetimes são outro tipo de genérico que já estamos usando. Em vez de
garantir que um tipo tenha o comportamento que queremos, os lifetimes garantem
que as referências sejam válidas pelo tempo que precisarmos.

Um detalhe que não discutimos na seção [“Referências e
empréstimos”][references-and-borrowing]<!-- ignore --> do Capítulo 4 é que toda
referência em Rust tem um lifetime, que é o escopo em que essa referência é
válida. Na maioria das vezes, os lifetimes são implícitos e inferidos, assim
como na maioria das vezes os tipos são inferidos. Só precisamos anotar os tipos
quando há vários tipos possíveis. De maneira semelhante, precisamos anotar os
lifetimes quando os lifetimes das referências podem se relacionar de várias
maneiras diferentes. O Rust exige que anotemos essas relações usando parâmetros
de lifetime genéricos para garantir que as referências efetivamente usadas em
tempo de execução sejam de fato válidas.

A maioria das outras linguagens de programação nem sequer tem o conceito de
anotação de lifetimes, por isso a ideia vai parecer pouco familiar. Embora não
abordemos os lifetimes em sua totalidade neste capítulo, discutiremos formas
comuns em que você pode encontrar a sintaxe de lifetimes para que se familiarize
com o conceito.

<!-- Old headings. Do not remove or links may break. -->

<a id="preventing-dangling-references-with-lifetimes"></a>

### Referências pendentes

O principal objetivo dos lifetimes é evitar referências pendentes que, se fossem
permitidas, fariam um programa fazer referência a dados diferentes daqueles a
que pretendia se referir. Considere o programa da Listagem 10-16, que tem um
escopo externo e um escopo interno.

<Listing number="10-16" caption="Uma tentativa de usar uma referência cujo valor saiu de escopo">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-16/src/main.rs}}
```

</Listing>

> Note: Os exemplos das Listagens 10-16, 10-17 e 10-23 declaram variáveis sem
> lhes dar um valor inicial para que o nome da variável exista no escopo
> externo. À primeira vista, isso pode parecer contradizer o fato de o
> Rust não ter valores nulos. No entanto, se tentarmos usar uma variável
> antes de atribuir um valor a ela, receberemos um erro em tempo de
> compilação, o que mostra que, de fato, o Rust não permite valores nulos.

O escopo externo declara uma variável chamada `r` sem valor inicial, e o escopo
interno declara uma variável chamada `x` com o valor inicial `5`. Dentro do
escopo interno, tentamos definir o valor de `r` como uma referência a `x`. Em
seguida, o escopo interno termina e tentamos imprimir o valor em `r`. Esse
código não compilará porque o valor ao qual `r` se refere saiu de escopo antes
de tentarmos usá-lo. Veja a mensagem de erro:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-16/output.txt}}
```

A mensagem de erro diz que a variável `x` “não vive tempo suficiente”. Isso
ocorre porque `x` estará fora de escopo quando o escopo interno terminar na
linha 7. Mas `r` ainda é válida no escopo externo. Como seu escopo é maior,
dizemos que ela “vive mais”. Se o Rust permitisse que esse código funcionasse,
`r` estaria fazendo referência à memória desalocada quando `x` saiu de escopo, e
nada que tentássemos fazer com `r` funcionaria corretamente. Então, como o Rust
determina que esse código é inválido? Ele usa um verificador de empréstimos.

### O verificador de empréstimos

O compilador Rust tem um _verificador de empréstimos_ que compara escopos para
determinar se todos os empréstimos são válidos. A Listagem 10-17 mostra o mesmo
código da Listagem 10-16, mas com anotações que mostram os lifetimes das
variáveis.

<Listing number="10-17" caption="Anotações dos lifetimes de `r` e `x`, chamados de `'a` e `'b`, respectivamente">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-17/src/main.rs}}
```

</Listing>

Aqui, anotamos o lifetime de `r` com `'a` e o lifetime de `x` com `'b`. Como
você pode ver, o bloco interno `'b` é muito menor que o bloco externo de
lifetime `'a`. Em tempo de compilação, o Rust compara a duração dos dois
lifetimes e vê que `r` tem um lifetime `'a`, mas se refere a uma região de
memória com um lifetime `'b`. O programa é rejeitado porque `'b` é mais curto
que `'a`. Aquilo a que a referência se refere não vive tanto quanto a própria
referência.

A Listagem 10-18 corrige o código para que não tenha uma referência pendente e
compile sem nenhum erro.

<Listing number="10-18" caption="Uma referência válida porque os dados têm um lifetime mais longo que o da referência">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-18/src/main.rs}}
```

</Listing>

Aqui, `x` tem o lifetime `'b`, que nesse caso é maior que `'a`. Isso significa
que `r` pode fazer referência a `x` porque o Rust sabe que a referência em `r`
será sempre válida enquanto `x` for válida.

Agora que você sabe onde estão os lifetimes das referências e como o Rust
analisa os lifetimes para garantir que as referências sejam sempre válidas,
vamos explorar os lifetimes genéricos nos parâmetros e valores de retorno de
funções.

### Lifetimes genéricos em funções

Escreveremos uma função que retorna o mais longo de dois slices de string. Essa
função receberá dois slices de string e retornará um único slice de string.
Depois que implementarmos a função `longest`, o código da Listagem 10-19 deverá
imprimir `The longest string is abcd`.

<Listing number="10-19" file-name="src/main.rs" caption="Uma função `main` que chama a função `longest` para encontrar o mais longo de dois slices de string">

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-19/src/main.rs}}
```

</Listing>

Observe que queremos que a função receba slices de string, que são referências,
em vez de strings, porque não queremos que a função `longest` assuma o ownership
de seus parâmetros. Consulte [“Slices de string como
parâmetros”][string-slices-as-parameters]<!-- ignore --> no Capítulo 4 para
saber mais sobre por que os parâmetros que usamos na Listagem 10-19 são os que
queremos.

Se tentarmos implementar a função `longest` como mostra a Listagem 10-20, ela
não compilará.

<Listing number="10-20" file-name="src/main.rs" caption="Uma implementação da função `longest` que retorna o mais longo de dois slices de string, mas ainda não compila">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-20/src/main.rs:here}}
```

</Listing>

Em vez disso, recebemos o seguinte erro que fala de lifetimes:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-20/output.txt}}
```

O texto de ajuda revela que o tipo de retorno precisa de um parâmetro de
lifetime genérico porque o Rust não consegue determinar se a referência
retornada se refere a `x` ou a `y`. Na verdade, nós também não sabemos, porque o
bloco `if` no corpo dessa função retorna uma referência a `x` e o bloco `else`
retorna uma referência a `y`!

Ao definir essa função, não sabemos os valores concretos que serão passados a
ela, portanto não sabemos se será executado o caso `if` ou o caso `else`. Também
não conhecemos os lifetimes concretos das referências que serão passadas, por
isso não podemos examinar os escopos como fizemos nas Listagens 10-17 e 10-18
para determinar se a referência que retornarmos será sempre válida. O
verificador de empréstimos também não consegue determinar isso, porque não sabe
como os lifetimes de `x` e `y` se relacionam com o lifetime do valor de retorno.
Para corrigir esse erro, adicionaremos parâmetros de lifetime genéricos que
definem a relação entre as referências para que o verificador de empréstimos
possa realizar sua análise.

### Sintaxe de anotação de lifetimes

As anotações de lifetime não alteram o tempo de vida de nenhuma das referências.
Elas descrevem as relações entre os lifetimes de várias referências sem afetar
esses lifetimes. Assim como as funções podem aceitar qualquer tipo quando a
assinatura especifica um parâmetro de tipo genérico, elas podem aceitar
referências com qualquer lifetime ao especificar um parâmetro de lifetime
genérico.

As anotações de lifetime têm uma sintaxe um pouco incomum. Os nomes dos
parâmetros de lifetime devem começar com um apóstrofo (`'`) e costumam ser
escritos inteiramente em minúsculas e ser bem curtos, como os tipos genéricos. A
maioria das pessoas usa o nome `'a` para a primeira anotação de lifetime.
Colocamos as anotações de parâmetros de lifetime depois do `&` de uma
referência, usando um espaço para separar a anotação do tipo da referência.

Veja alguns exemplos: uma referência a um `i32` sem parâmetro de lifetime, uma
referência a um `i32` com um parâmetro de lifetime chamado `'a` e uma referência
mutável a um `i32` que também tem o lifetime `'a`:

```rust,ignore
&i32        // a reference
&'a i32     // a reference with an explicit lifetime
&'a mut i32 // a mutable reference with an explicit lifetime
```

Uma anotação de lifetime por si só não tem muito significado, porque a
finalidade das anotações é informar ao Rust como os parâmetros de lifetime
genéricos de várias referências se relacionam entre si. Vamos examinar como as
anotações de lifetime se relacionam no contexto da função `longest`.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-function-signatures"></a>

### Em assinaturas de funções

Para usar anotações de lifetime em assinaturas de funções, precisamos declarar
os parâmetros de lifetime genéricos entre sinais de menor e maior, entre o nome
da função e a lista de parâmetros, assim como fizemos com os parâmetros de tipo
genéricos.

Queremos que a assinatura expresse a seguinte restrição: a referência retornada
será válida enquanto ambos os parâmetros forem válidos. Essa é a relação entre
os lifetimes dos parâmetros e o do valor de retorno. Vamos dar ao lifetime o
nome `'a` e depois adicioná-lo a cada referência, como mostra a Listagem 10-21.

<Listing number="10-21" file-name="src/main.rs" caption="Definição da função `longest` que especifica que todas as referências na assinatura devem ter o mesmo lifetime `'a`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-21/src/main.rs:here}}
```

</Listing>

Esse código deve compilar e produzir o resultado que queremos quando o usarmos
com a função `main` da Listagem 10-19.

A assinatura da função agora informa ao Rust que, para algum lifetime `'a`, a
função recebe dois parâmetros, ambos slices de string que vivem pelo menos tanto
quanto o lifetime `'a`. A assinatura da função também informa ao Rust que o
slice de string retornado pela função viverá pelo menos tanto quanto o lifetime
`'a`. Na prática, isso significa que o lifetime da referência retornada pela
função `longest` é igual ao menor dos lifetimes dos valores aos quais os
argumentos da função se referem. Queremos que o Rust use essas relações ao
analisar esse código.

Lembre-se de que, ao especificar os parâmetros de lifetime na assinatura dessa
função, não estamos alterando os lifetimes de nenhum dos valores passados ou
retornados. Estamos especificando que o verificador de empréstimos deve rejeitar
quaisquer valores que não atendam a essas restrições. Observe que a função
`longest` não precisa saber exatamente quanto tempo `x` e `y` viverão, apenas
que é possível substituir `'a` por algum escopo que satisfaça essa assinatura.

Ao anotar lifetimes em funções, colocamos as anotações na assinatura da função,
não no corpo. As anotações de lifetime passam a fazer parte do contrato da
função, assim como os tipos na assinatura. Incluir o contrato de lifetimes nas
assinaturas das funções permite que a análise feita pelo compilador Rust seja
mais simples. Se houver um problema na maneira como uma função é anotada ou
chamada, os erros do compilador poderão apontar com mais precisão para a parte
do nosso código e as restrições envolvidas. Se, em vez disso, o compilador Rust
fizesse mais inferências sobre as relações que pretendíamos estabelecer entre os
lifetimes, talvez só conseguisse apontar para um uso do nosso código a muitos
passos de distância da causa do problema.

Quando passamos referências concretas a `longest`, o lifetime concreto que
substitui `'a` é a parte do escopo de `x` que se sobrepõe ao escopo de `y`. Em
outras palavras, o lifetime genérico `'a` receberá o lifetime concreto igual ao
menor dos lifetimes de `x` e `y`. Como anotamos a referência retornada com o
mesmo parâmetro de lifetime `'a`, a referência retornada também será válida pelo
tempo que durar o menor dos lifetimes de `x` e `y`.

Vamos ver como as anotações de lifetime restringem a função `longest` passando
referências que têm lifetimes concretos diferentes. A Listagem 10-22 é um
exemplo simples.

<Listing number="10-22" file-name="src/main.rs" caption="Uso da função `longest` com referências a valores de `String` que têm lifetimes concretos diferentes">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-22/src/main.rs:here}}
```

</Listing>

Neste exemplo, `string1` é válida até o fim do escopo externo, `string2` é
válida até o fim do escopo interno e `result` faz referência a algo válido até o
fim do escopo interno. Execute esse código e você verá que o verificador de
empréstimos o aprova. Ele compilará e imprimirá `The longest string
is long string is long`.

A seguir, vamos experimentar um exemplo que mostra que o lifetime da referência
em `result` deve ser o menor dos lifetimes dos dois argumentos. Moveremos a
declaração da variável `result` para fora do escopo interno, mas deixaremos a
atribuição do valor à variável `result` dentro do escopo que contém `string2`.
Depois, moveremos o `println!` que usa `result` para fora do escopo interno,
após o fim desse escopo. O código da Listagem 10-23 não compilará.

<Listing number="10-23" file-name="src/main.rs" caption="Tentativa de usar `result` depois que `string2` saiu de escopo">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-23/src/main.rs:here}}
```

</Listing>

Quando tentamos compilar esse código, recebemos este erro:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-23/output.txt}}
```

O erro mostra que, para que `result` fosse válida na instrução `println!`,
`string2` precisaria ser válida até o fim do escopo externo. O Rust sabe disso
porque anotamos os lifetimes dos parâmetros e dos valores de retorno da função
usando o mesmo parâmetro de lifetime `'a`.

Como seres humanos, podemos olhar para esse código e ver que `string1` é mais
longa que `string2` e, portanto, `result` conterá uma referência a `string1`.
Como `string1` ainda não saiu de escopo, uma referência a `string1` ainda será
válida na instrução `println!`. No entanto, o compilador não consegue perceber
que a referência é válida nesse caso. Informamos ao Rust que o lifetime da
referência retornada pela função `longest` é igual ao menor dos lifetimes das
referências passadas. Por isso, o verificador de empréstimos rejeita o código da
Listagem 10-23 por poder conter uma referência inválida.

Experimente criar outros testes em que variem os valores e os lifetimes das
referências passadas à função `longest` e a forma como a referência retornada é
usada. Antes de compilar, formule hipóteses sobre se seus experimentos passarão
ou não pelo verificador de empréstimos. Depois, veja se acertou!

<!-- Old headings. Do not remove or links may break. -->

<a id="thinking-in-terms-of-lifetimes"></a>

### Relações

A maneira como você precisa especificar os parâmetros de lifetime depende do que
a função faz. Por exemplo, se alterássemos a implementação da função `longest`
para sempre retornar o primeiro parâmetro em vez do slice de string mais longo,
não precisaríamos especificar um lifetime no parâmetro `y`. O código a seguir
compilará:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-08-only-one-reference-with-lifetime/src/main.rs:here}}
```

</Listing>

Especificamos um parâmetro de lifetime `'a` para o parâmetro `x` e o tipo de
retorno, mas não para o parâmetro `y`, porque o lifetime de `y` não tem nenhuma
relação com o lifetime de `x` ou do valor de retorno.

Ao retornar uma referência de uma função, o parâmetro de lifetime do tipo de
retorno precisa corresponder ao parâmetro de lifetime de um dos parâmetros da
função. Se a referência retornada _não_ se referir a um dos parâmetros, ela
deverá se referir a um valor criado dentro dessa função. No entanto, essa seria
uma referência pendente porque o valor sairá de escopo no fim da função.
Considere esta tentativa de implementar a função `longest`, que não compilará:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-09-unrelated-lifetime/src/main.rs:here}}
```

</Listing>

Aqui, embora tenhamos especificado um parâmetro de lifetime `'a` para o tipo de
retorno, essa implementação não compilará porque o lifetime do valor de retorno
não tem nenhuma relação com o lifetime dos parâmetros. Veja a mensagem de erro
que recebemos:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-09-unrelated-lifetime/output.txt}}
```

O problema é que `result` sai de escopo e é liberada no fim da função `longest`.
Também estamos tentando retornar da função uma referência a `result`. Não há
como especificar parâmetros de lifetime que mudem o fato de a referência ficar
pendente, e o Rust não nos deixa criar uma referência pendente. Nesse caso, a
melhor solução seria retornar um tipo de dados com ownership em vez de uma
referência, para que a função que fez a chamada passasse a ser responsável por
liberar o valor.

Em última análise, a sintaxe de lifetimes serve para relacionar os lifetimes dos
diversos parâmetros e valores de retorno das funções. Uma vez estabelecidas
essas relações, o Rust tem informações suficientes para permitir operações
seguras quanto à memória e proibir operações que criariam ponteiros pendentes ou
violariam a segurança da memória de alguma outra forma.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-struct-definitions"></a>

### Em definições de structs

Até agora, todas as structs que definimos contêm tipos com ownership. Podemos
definir structs que contenham referências, mas, nesse caso, precisaríamos
adicionar uma anotação de lifetime a cada referência na definição da struct. A
Listagem 10-24 apresenta uma struct chamada `ImportantExcerpt` que contém um
slice de string.

<Listing number="10-24" file-name="src/main.rs" caption="Uma struct que contém uma referência e, por isso, exige uma anotação de lifetime">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-24/src/main.rs}}
```

</Listing>

Essa struct tem um único campo, `part`, que contém um slice de string, que é uma
referência. Assim como fazemos com tipos de dados genéricos, declaramos o nome
do parâmetro de lifetime genérico entre sinais de menor e maior após o nome da
struct para podermos usar o parâmetro de lifetime no corpo da definição da
struct. Essa anotação significa que uma instância de `ImportantExcerpt` não pode
viver mais que a referência que contém no campo `part`.

A função `main` aqui cria uma instância da struct `ImportantExcerpt` que contém
uma referência à primeira frase da `String` que pertence à variável `novel`. Os
dados em `novel` existem antes da criação da instância de `ImportantExcerpt`.
Além disso, `novel` só sai de escopo depois que `ImportantExcerpt` sai de
escopo, portanto a referência na instância de `ImportantExcerpt` é válida.

### Elisão de lifetimes

Você aprendeu que toda referência tem um lifetime e que precisa especificar
parâmetros de lifetime para funções ou structs que usam referências. No entanto,
na Listagem 4-9, tínhamos uma função, mostrada novamente na Listagem 10-25, que
compilava sem anotações de lifetime.

<Listing number="10-25" file-name="src/lib.rs" caption="Uma função que definimos na Listagem 4-9 e que compilava sem anotações de lifetime, embora o parâmetro e o tipo de retorno sejam referências">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-25/src/main.rs:here}}
```

</Listing>

O motivo pelo qual essa função compila sem anotações de lifetime é histórico.
Nas primeiras versões do Rust (anteriores à 1.0), esse código não teria
compilado, porque toda referência precisava de um lifetime explícito. Naquela
época, a assinatura da função teria sido escrita assim:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &'a str {
```

Depois de escrever muito código Rust, a equipe do Rust percebeu que os
programadores Rust inseriam repetidamente as mesmas anotações de lifetime em
determinadas situações. Essas situações eram previsíveis e seguiam alguns
padrões determinísticos. Os desenvolvedores programaram esses padrões no código
do compilador para que o verificador de empréstimos pudesse inferir os lifetimes
nessas situações e não precisasse de anotações explícitas.

Esse trecho da história do Rust é relevante porque é possível que surjam mais
padrões determinísticos e que eles sejam adicionados ao compilador. No futuro,
talvez sejam necessárias ainda menos anotações de lifetime.

Os padrões programados na análise de referências do Rust são chamados de _regras
de elisão de lifetimes_. Não são regras que os programadores devam seguir. São
um conjunto de casos específicos que o compilador considerará e, se o seu código
se encaixar nesses casos, você não precisará escrever os lifetimes
explicitamente.

As regras de elisão não fornecem inferência completa. Se ainda houver
ambiguidade quanto aos lifetimes das referências depois que o Rust aplicar as
regras, o compilador não tentará adivinhar qual deve ser o lifetime das
referências restantes. Em vez de adivinhar, o compilador apresentará um erro que
você pode resolver adicionando as anotações de lifetime.

Os lifetimes nos parâmetros de funções ou métodos são chamados de _lifetimes de
entrada_, e os lifetimes nos valores de retorno são chamados de _lifetimes de
saída_.

O compilador usa três regras para determinar os lifetimes das referências quando
não há anotações explícitas. A primeira regra se aplica aos lifetimes de
entrada, e a segunda e a terceira se aplicam aos lifetimes de saída. Se o
compilador chegar ao fim das três regras e ainda houver referências cujos
lifetimes não consiga determinar, ele parará com um erro. Essas regras se
aplicam tanto às definições de `fn` quanto aos blocos `impl`.

A primeira regra é que o compilador atribui um parâmetro de lifetime a cada
parâmetro que seja uma referência. Em outras palavras, uma função com um
parâmetro recebe um parâmetro de lifetime, `fn foo<'a>(x: &'a i32)`. Uma função
com dois parâmetros recebe dois parâmetros de lifetime distintos,
`fn foo<'a, 'b>(x: &'a i32,
y: &'b i32)`, e assim por diante.

A segunda regra é que, se houver exatamente um parâmetro de lifetime de entrada,
esse lifetime será atribuído a todos os parâmetros de lifetime de saída:
`fn foo<'a>(x: &'a i32)
-> &'a i32`.

A terceira regra é que, se houver vários parâmetros de lifetime de entrada, mas
um deles for `&self` ou `&mut self` por se tratar de um método, o lifetime de
`self` será atribuído a todos os parâmetros de lifetime de saída. Essa terceira
regra torna a leitura e a escrita de métodos muito mais agradáveis porque são
necessários menos símbolos.

Vamos fingir que somos o compilador. Aplicaremos essas regras para determinar os
lifetimes das referências na assinatura da função `first_word` da Listagem
10-25. A assinatura começa sem nenhum lifetime associado às referências:

```rust,ignore
fn first_word(s: &str) -> &str {
```

Em seguida, o compilador aplica a primeira regra, que especifica que cada
parâmetro recebe seu próprio lifetime. Vamos chamá-lo de `'a`, como de costume,
de modo que agora a assinatura fica assim:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &str {
```

A segunda regra se aplica porque há exatamente um lifetime de entrada. A segunda
regra especifica que o lifetime do único parâmetro de entrada é atribuído ao
lifetime de saída, de modo que agora a assinatura fica assim:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &'a str {
```

Agora todas as referências na assinatura dessa função têm lifetimes, e o
compilador pode continuar sua análise sem precisar que o programador anote os
lifetimes na assinatura da função.

Vamos examinar outro exemplo, desta vez usando a função `longest`, que não tinha
parâmetros de lifetime quando começamos a trabalhar com ela na Listagem 10-20:

```rust,ignore
fn longest(x: &str, y: &str) -> &str {
```

Vamos aplicar a primeira regra. Cada parâmetro recebe seu próprio lifetime.
Desta vez, temos dois parâmetros em vez de um, portanto temos dois lifetimes:

```rust,ignore
fn longest<'a, 'b>(x: &'a str, y: &'b str) -> &str {
```

Você pode ver que a segunda regra não se aplica porque há mais de um lifetime de
entrada. A terceira regra também não se aplica porque `longest` é uma função e
não um método, portanto nenhum dos parâmetros é `self`. Mesmo depois de
percorrermos as três regras, ainda não conseguimos determinar qual é o lifetime
do tipo de retorno. Foi por isso que recebemos um erro ao tentar compilar o
código da Listagem 10-20. O compilador percorreu as regras de elisão de
lifetimes, mas ainda assim não conseguiu determinar todos os lifetimes das
referências na assinatura.

Como a terceira regra só se aplica mesmo às assinaturas de métodos, a seguir
examinaremos os lifetimes nesse contexto para ver por que, graças à terceira
regra, raramente precisamos anotar lifetimes em assinaturas de métodos.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-method-definitions"></a>

### Em definições de métodos

Ao implementar métodos em uma struct com lifetimes, usamos a mesma sintaxe dos
parâmetros de tipo genéricos, como mostra a Listagem 10-11. O lugar em que
declaramos e usamos os parâmetros de lifetime depende de estarem relacionados
aos campos da struct ou aos parâmetros e valores de retorno do método.

Os nomes dos lifetimes dos campos de uma struct sempre precisam ser declarados
depois da palavra-chave `impl` e usados depois do nome da struct porque esses
lifetimes fazem parte do tipo da struct.

Nas assinaturas de métodos dentro do bloco `impl`, as referências podem estar
vinculadas ao lifetime das referências nos campos da struct ou ser
independentes. Além disso, as regras de elisão de lifetimes muitas vezes tornam
desnecessárias as anotações de lifetime nas assinaturas de métodos. Vamos ver
alguns exemplos usando a struct chamada `ImportantExcerpt` que definimos na
Listagem 10-24.

Primeiro, usaremos um método chamado `level` cujo único parâmetro é uma
referência a `self` e cujo valor de retorno é um `i32`, que não é uma referência
a nada:

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-10-lifetimes-on-methods/src/main.rs:1st}}
```

A declaração do parâmetro de lifetime depois de `impl` e seu uso depois do nome
do tipo são obrigatórios, mas, graças à primeira regra de elisão, não precisamos
anotar o lifetime da referência a `self`.

Veja um exemplo em que se aplica a terceira regra de elisão de lifetimes:

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-10-lifetimes-on-methods/src/main.rs:3rd}}
```

Há dois lifetimes de entrada, portanto o Rust aplica a primeira regra de elisão
de lifetimes e dá tanto a `&self` quanto a `announcement` seus próprios
lifetimes. Em seguida, como um dos parâmetros é `&self`, o tipo de retorno
recebe o lifetime de `&self`, e todos os lifetimes ficam determinados.

### O lifetime estático

Um lifetime especial que precisamos discutir é `'static`, que indica que a
referência em questão _pode_ viver durante toda a execução do programa. Todos os
literais de string têm o lifetime `'static`, que podemos anotar da seguinte
forma:

```rust
let s: &'static str = "I have a static lifetime.";
```

O texto dessa string é armazenado diretamente no binário do programa, que está
sempre disponível. Portanto, o lifetime de todos os literais de string é
`'static`.

Talvez você veja sugestões em mensagens de erro para usar o lifetime `'static`.
Mas, antes de especificar `'static` como lifetime de uma referência, pense se a
referência que você tem realmente vive durante toda a execução do programa e se
é isso que você quer. Na maioria das vezes, uma mensagem de erro que sugere o
lifetime `'static` resulta de uma tentativa de criar uma referência pendente ou
de uma incompatibilidade entre os lifetimes disponíveis. Nesses casos, a solução
é corrigir esses problemas, e não especificar o lifetime `'static`.

<!-- Old headings. Do not remove or links may break. -->

<a id="generic-type-parameters-trait-bounds-and-lifetimes-together"></a>

## Parâmetros de tipo genérico, limites de traits e lifetimes

Vamos examinar brevemente a sintaxe para especificar parâmetros de tipo
genéricos, limites de traits e lifetimes em uma única função!

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-11-generics-traits-and-lifetimes/src/main.rs:here}}
```

Esta é a função `longest` da Listagem 10-21, que retorna o mais longo de dois
slices de string. Mas agora ela tem um parâmetro extra chamado `ann` do tipo
genérico `T`, que pode ser preenchido por qualquer tipo que implemente a trait
`Display`, conforme especificado pela cláusula `where`. Esse parâmetro extra
será impresso usando `{}`, por isso o limite da trait `Display` é necessário.
Como os lifetimes são uma espécie de genérico, as declarações do parâmetro de
lifetime `'a` e do parâmetro de tipo genérico `T` ficam na mesma lista entre os
sinais de menor e maior após o nome da função.

## Resumo

Vimos muita coisa neste capítulo! Agora que você conhece os parâmetros de tipo
genéricos, as traits e os limites de traits e os parâmetros de lifetime
genéricos, está pronto para escrever código sem repetição que funcione em muitas
situações diferentes. Os parâmetros de tipo genéricos permitem aplicar o código
a diferentes tipos. As traits e os limites de traits garantem que, embora os
tipos sejam genéricos, tenham o comportamento de que o código precisa. Você
aprendeu a usar anotações de lifetime para garantir que esse código flexível não
tenha nenhuma referência pendente. E toda essa análise ocorre em tempo de
compilação, o que não afeta o desempenho em tempo de execução!

Acredite se quiser, ainda há muito a aprender sobre os assuntos que discutimos
neste capítulo. O Capítulo 18 trata dos objetos de trait, outra maneira de usar
traits. Também há situações mais complexas envolvendo anotações de lifetime das
quais você só precisará em cenários muito avançados. Para esses casos, consulte
a [Rust Reference][reference]. Mas, a seguir, você aprenderá a escrever testes
em Rust para poder ter certeza de que seu código está funcionando como deveria.

[references-and-borrowing]: ch04-02-references-and-borrowing.html#references-and-borrowing
[string-slices-as-parameters]: ch04-03-slices.html#string-slices-as-parameters
[reference]: ../reference/trait-bounds.html
