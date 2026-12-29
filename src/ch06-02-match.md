<!-- Old headings. Do not remove or links may break. -->

<a id="the-match-control-flow-operator"></a>

## The `match` Control Flow Construct

O Rust tem uma construção de controle de fluxo extremamente poderosa chamada
`match`, que permite comparar um valor com uma série de padrões e depois
executar código de acordo com o padrão correspondente. Os padrões podem ser
compostos de valores literais, nomes de variáveis, curingas e muitas outras
coisas. O [Capítulo 19][ch19-00-patterns]<!-- ignore --> aborda todos os tipos
de padrões e o que eles fazem. O poder de `match` vem da expressividade dos
padrões e do fato de o compilador confirmar que todos os casos possíveis são
tratados.

Imagine uma expressão `match` como uma máquina de separar moedas: as moedas
deslizam por uma pista com furos de vários tamanhos ao longo do percurso, e cada
moeda cai pelo primeiro furo que encontra em que cabe. Da mesma forma, os
valores passam por cada padrão em um `match` e, no primeiro padrão em que um
valor “cabe”, ele cai no bloco de código associado para ser usado durante a
execução.

Por falar em moedas, vamos usá-las como exemplo de uso de `match`! Podemos
escrever uma função que recebe uma moeda desconhecida dos Estados Unidos e, de
maneira semelhante à máquina de contar moedas, determina qual é a moeda e
retorna seu valor em centavos, como mostra a Listagem 6-3.

<Listing number="6-3" caption="Um enum e uma expressão `match` que tem como padrões as variantes do enum">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-03/src/main.rs:here}}
```

</Listing>

Vamos analisar o `match` na função `value_in_cents` por partes. Primeiro,
escrevemos a palavra-chave `match` seguida de uma expressão, que neste caso é o
valor `coin`. Isso parece muito semelhante a uma expressão condicional usada com
`if`, mas há uma grande diferença: com `if`, a condição precisa resultar em um
valor booleano, mas aqui pode ser de qualquer tipo. O tipo de `coin` neste
exemplo é o enum `Coin` que definimos na primeira linha.

Em seguida vêm os braços de `match`. Um braço tem duas partes: um padrão e um
trecho de código. O primeiro braço aqui tem como padrão o valor `Coin::Penny`,
seguido do operador `=>`, que separa o padrão do código a executar. Neste caso,
o código é apenas o valor `1`. Cada braço é separado do seguinte por uma
vírgula.

Quando a expressão `match` é executada, ela compara o valor resultante com o
padrão de cada braço, em ordem. Se um padrão corresponder ao valor, o código
associado a esse padrão será executado. Se o padrão não corresponder ao valor, a
execução passará ao próximo braço, assim como em uma máquina de separar moedas.
Podemos ter quantos braços forem necessários: na Listagem 6-3, nosso `match` tem
quatro braços.

O código associado a cada braço é uma expressão, e o valor resultante da
expressão no braço correspondente é o valor retornado pela expressão `match`
inteira.

Em geral, não usamos chaves se o código do braço de match for curto, como na
Listagem 6-3, em que cada braço apenas retorna um valor. Se quiser executar
várias linhas de código em um braço de match, você deverá usar chaves e, nesse
caso, a vírgula após o braço será opcional. Por exemplo, o código a seguir
imprime “Lucky penny!” toda vez que o método é chamado com um `Coin::Penny`, mas
ainda retorna o último valor do bloco, `1`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-08-match-arm-multiple-lines/src/main.rs:here}}
```

### Patterns That Bind to Values

Outro recurso útil dos braços de match é que eles podem se vincular às partes
dos valores que correspondem ao padrão. É assim que podemos extrair valores das
variantes de um enum.

Como exemplo, vamos alterar uma das variantes do nosso enum para armazenar dados
dentro dela. De 1999 a 2008, os Estados Unidos cunharam moedas de 25 centavos
com desenhos diferentes para cada um dos 50 estados em uma das faces. Nenhuma
outra moeda recebeu desenhos dos estados, portanto só as moedas de 25 centavos
têm esse valor adicional. Podemos acrescentar essa informação ao nosso `enum`
alterando a variante `Quarter` para que armazene um valor `UsState`, como
fizemos na Listagem 6-4.

<Listing number="6-4" caption="Um enum `Coin` em que a variante `Quarter` também armazena um valor `UsState`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-04/src/main.rs:here}}
```

</Listing>

Vamos imaginar que um amigo esteja tentando colecionar as moedas de 25 centavos
dos 50 estados. Enquanto separamos nosso troco por tipo de moeda, também diremos
em voz alta o nome do estado associado a cada moeda de 25 centavos para que, se
for uma que nosso amigo ainda não tem, ele possa adicioná-la à coleção.

Na expressão match desse código, acrescentamos uma variável chamada `state` ao
padrão que corresponde aos valores da variante `Coin::Quarter`. Quando houver
uma correspondência com `Coin::Quarter`, a variável `state` será vinculada ao
valor do estado daquela moeda. Podemos então usar `state` no código desse braço,
assim:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-09-variable-in-pattern/src/main.rs:here}}
```

Se chamássemos `value_in_cents(Coin::Quarter(UsState::Alaska))`, o valor de
`coin` seria `Coin::Quarter(UsState::Alaska)`. Ao comparar esse valor com cada
um dos braços de match, não encontramos correspondência até chegar a
`Coin::Quarter(state)`. Nesse ponto, o valor vinculado a `state` será
`UsState::Alaska`. Podemos então usar essa vinculação na expressão `println!`,
extraindo assim o valor interno do estado da variante do enum `Coin`
correspondente a `Quarter`.

<!-- Old headings. Do not remove or links may break. -->

<a id="matching-with-optiont"></a>

### O padrão de `Option<T>` com `match`


Na seção anterior, queríamos obter o valor interno de tipo `T` no caso de `Some`
ao usar `Option<T>`. Também podemos tratar `Option<T>` usando `match`, como
fizemos com o enum `Coin`! Em vez de comparar moedas, compararemos as variantes
de `Option<T>`, mas o funcionamento da expressão `match` continua o mesmo.

Suponha que queiramos escrever uma função que receba um `Option<i32>` e, se
houver um valor dentro dele, some 1 a esse valor. Se não houver um valor dentro
dele, a função deverá retornar o valor `None` sem tentar realizar nenhuma
operação.

Graças a `match`, é muito fácil escrever essa função, que ficará como mostra a
Listagem 6-5.

<Listing number="6-5" caption="Uma função que usa uma expressão `match` em um `Option<i32>`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:here}}
```

</Listing>

Vamos examinar a primeira execução de `plus_one` em mais detalhes. Quando
chamamos `plus_one(five)`, a variável `x` no corpo de `plus_one` tem o valor
`Some(5)`. Em seguida, comparamos esse valor com cada braço de match:

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:first_arm}}
```

O valor `Some(5)` não corresponde ao padrão `None`, então passamos ao braço
seguinte:

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:second_arm}}
```

Será que `Some(5)` corresponde a `Some(i)`? Sim! Temos a mesma variante. A
variável `i` vincula-se ao valor contido em `Some`, de modo que `i` assume o
valor `5`. O código do braço de match é então executado, de modo que somamos 1
ao valor de `i` e criamos um novo valor `Some` com o total `6` dentro dele.

Agora vamos considerar a segunda chamada a `plus_one` na Listagem 6-5, em que
`x` é `None`. Entramos no `match` e fazemos a comparação com o primeiro braço:

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:first_arm}}
```

Há correspondência! Não há um valor ao qual somar, então o programa para e
retorna o valor `None` à direita de `=>`. Como houve correspondência com o
primeiro braço, nenhum outro braço é comparado.

Combinar `match` e enums é útil em muitas situações. Você verá muito este padrão
no código Rust: usar `match` com um enum, vincular uma variável aos dados dentro
dele e então executar código com base nesses dados. É um pouco complicado no
início, mas, quando se acostumar, você vai desejar ter esse recurso em todas as
linguagens. Ele é sempre um dos favoritos dos usuários.

### As correspondências são exaustivas

Há outro aspecto de `match` que precisamos discutir: os padrões dos braços devem
abranger todas as possibilidades. Considere esta versão da nossa função
`plus_one`, que tem um erro e não compilará:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-10-non-exhaustive-match/src/main.rs:here}}
```

Não tratamos o caso `None`, por isso esse código causará um erro. Felizmente, é
um erro que o Rust sabe detectar. Se tentarmos compilar o código, receberemos
este erro:

```console
{{#include ../listings/ch06-enums-and-pattern-matching/no-listing-10-non-exhaustive-match/output.txt}}
```

O Rust sabe que não cobrimos todos os casos possíveis e sabe até qual padrão
esquecemos! As correspondências em Rust são _exaustivas_: precisamos esgotar
todas as possibilidades, até a última, para que o código seja válido.
Especialmente no caso de `Option<T>`, ao nos impedir de esquecer de tratar
explicitamente o caso `None`, o Rust nos protege de presumir que temos um valor
quando poderíamos ter um nulo, tornando impossível o erro de um bilhão de
dólares discutido anteriormente.

### Padrões que abrangem todos os casos e o marcador de posição `_`

Com enums, também podemos realizar ações especiais para alguns valores
específicos e uma única ação padrão para todos os demais valores. Imagine que
estamos implementando um jogo em que, se você tirar 3 nos dados, seu jogador não
se move e ganha um chapéu novo e elegante. Se tirar 7, seu jogador perde um
chapéu elegante. Para todos os outros valores, seu jogador avança esse número de
casas no tabuleiro. Veja um `match` que implementa essa lógica, com o resultado
do lançamento dos dados fixado no código em vez de um valor aleatório e toda a
lógica restante representada por funções sem corpo, pois implementá-las de fato
está fora do escopo deste exemplo:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-15-binding-catchall/src/main.rs:here}}
```

Nos dois primeiros braços, os padrões são os valores literais `3` e `7`. No
último braço, que abrange todos os outros valores possíveis, o padrão é a
variável a que escolhemos dar o nome `other`. O código executado no braço
`other` usa a variável passando-a para a função `move_player`.

Esse código compila, embora não tenhamos listado todos os valores possíveis de
um `u8`, porque o último padrão corresponderá a todos os valores não listados
especificamente. Esse padrão abrangente atende à exigência de que `match` seja
exaustivo. Observe que precisamos colocar o braço abrangente por último porque
os padrões são avaliados em ordem. Se o tivéssemos colocado antes, os demais
braços nunca seriam executados, por isso o Rust nos avisará se adicionarmos
braços depois de um braço abrangente!

O Rust também tem um padrão que podemos usar quando queremos abranger todos os
casos, mas não queremos _usar_ o valor no padrão abrangente: `_` é um padrão
especial que corresponde a qualquer valor sem se vincular a ele. Isso indica ao
Rust que não usaremos o valor, por isso o Rust não nos avisará sobre uma
variável não utilizada.

Vamos mudar as regras do jogo: agora, se você tirar qualquer número diferente de
3 ou 7, deverá jogar os dados novamente. Já não precisamos usar o valor do
padrão abrangente, por isso podemos alterar o código para usar `_` em vez da
variável chamada `other`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-16-underscore-catchall/src/main.rs:here}}
```

Este exemplo também atende à exigência de exaustividade porque ignoramos
explicitamente todos os outros valores no último braço. Não esquecemos nada.

Por fim, vamos mudar as regras do jogo mais uma vez para que nada mais aconteça
na sua vez se você tirar qualquer número diferente de 3 ou 7. Podemos expressar
isso usando o valor unitário (o tipo tupla vazia que mencionamos na seção [“O
tipo tupla”][tuples]<!-- ignore -->) como código associado ao braço `_`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-17-underscore-unit/src/main.rs:here}}
```

Aqui, dizemos explicitamente ao Rust que não usaremos nenhum outro valor que não
corresponda a um padrão de um braço anterior e que não queremos executar código
algum nesse caso.

Abordaremos mais aspectos dos padrões e da correspondência no [Capítulo
19][ch19-00-patterns]<!-- ignore -->. Por enquanto, vamos passar à sintaxe
`if let`, que pode ser útil em situações em que a expressão `match` é um pouco
extensa.

[tuples]: ch03-02-data-types.html#the-tuple-type
[ch19-00-patterns]: ch19-00-patterns.html
