## Implementação de um padrão de projeto orientado a objetos

O _padrão de estado_ é um padrão de projeto orientado a objetos. A essência do
padrão é definirmos um conjunto de estados que um valor pode ter internamente.
Os estados são representados por um conjunto de _objetos de estado_, e o
comportamento do valor muda de acordo com seu estado. Vamos trabalhar com o
exemplo de uma struct de postagem de blog que tem um campo para armazenar seu
estado, que será um objeto de estado do conjunto “rascunho”, “em revisão” ou
“publicada”.

Os objetos de estado compartilham funcionalidades. Em Rust, é claro, usamos
structs e traits em vez de objetos e herança. Cada objeto de estado é
responsável por seu próprio comportamento e por determinar quando deve passar
para outro estado. O valor que contém um objeto de estado nada sabe sobre os
diferentes comportamentos dos estados nem sobre quando fazer a transição entre
eles.

A vantagem de usar o padrão de estado é que, quando os requisitos de negócio do
programa mudarem, não precisaremos alterar o código do valor que contém o estado
nem o código que usa o valor. Só precisaremos atualizar o código dentro de um
dos objetos de estado para mudar suas regras ou talvez adicionar mais objetos de
estado.

Primeiro, implementaremos o padrão de estado de uma maneira mais tradicional na
orientação a objetos. Em seguida, usaremos uma abordagem um pouco mais natural
em Rust. Vamos começar a implementar de forma incremental um fluxo de trabalho
para postagens de blog usando o padrão de estado.

A funcionalidade final será a seguinte:

1. Uma postagem de blog começa como um rascunho vazio.
1. Quando o rascunho está pronto, solicita-se uma revisão da postagem.
1. Quando a postagem é aprovada, ela é publicada.
1. Somente postagens de blog publicadas retornam conteúdo para impressão, para
   que postagens não aprovadas não possam ser publicadas acidentalmente.

Qualquer outra tentativa de alteração em uma postagem deve ficar sem efeito. Por
exemplo, se tentarmos aprovar o rascunho de uma postagem de blog antes de termos
solicitado uma revisão, a postagem deve permanecer como rascunho não publicado.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-traditional-object-oriented-attempt"></a>

### Uma tentativa de usar o estilo tradicional de orientação a objetos

Há infinitas maneiras de estruturar o código para resolver o mesmo problema,
cada uma com diferentes vantagens e desvantagens. A implementação desta seção
segue um estilo mais tradicional de orientação a objetos, que é possível
escrever em Rust, mas que deixa de aproveitar alguns dos pontos fortes do Rust.
Mais adiante, demonstraremos uma solução diferente que ainda usa o padrão de
projeto orientado a objetos, mas é estruturada de uma maneira que pode parecer
menos familiar a programadores com experiência em orientação a objetos.
Compararemos as duas soluções para conhecer na prática as vantagens e
desvantagens de projetar código Rust de forma diferente do código em outras
linguagens.

A Listagem 18-11 mostra esse fluxo de trabalho em forma de código. Trata-se de
um exemplo de uso da API que implementaremos em um crate de biblioteca chamado
`blog`. Isso ainda não compila porque não implementamos o crate `blog`.

<Listing number="18-11" file-name="src/main.rs" caption="Código que demonstra o comportamento que queremos que nosso crate `blog` tenha">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-11/src/main.rs:all}}
```

</Listing>

Queremos permitir que o usuário crie um novo rascunho de postagem de blog com
`Post::new`. Queremos permitir a adição de texto à postagem de blog. Se
tentarmos obter o conteúdo da postagem imediatamente, antes da aprovação, não
devemos obter nenhum texto porque a postagem ainda é um rascunho. Adicionamos
`assert_eq!` ao código para fins de demonstração. Um excelente teste unitário
para isso seria verificar com uma asserção que o método `content` de um rascunho
de postagem de blog retorna uma string vazia, mas não vamos escrever testes para
este exemplo.

Em seguida, queremos possibilitar a solicitação de uma revisão da postagem e
queremos que `content` retorne uma string vazia enquanto se aguarda a revisão.
Quando a postagem receber aprovação, ela deverá ser publicada, o que significa
que o texto da postagem será retornado quando `content` for chamado.

Observe que o único tipo do crate com o qual estamos interagindo é o tipo
`Post`. Esse tipo usará o padrão de estado e conterá um valor que será um dos
três objetos de estado que representam os vários estados em que uma postagem
pode estar, ou seja, rascunho, em revisão ou publicada. A mudança de um estado
para outro será gerenciada internamente pelo tipo `Post`. Os estados mudam em
resposta aos métodos chamados pelos usuários de nossa biblioteca na instância de
`Post`, mas os usuários não precisam gerenciar as mudanças de estado
diretamente. Além disso, os usuários não podem cometer erros com os estados,
como publicar uma postagem antes que seja revisada.

<!-- Old headings. Do not remove or links may break. -->

<a id="defining-post-and-creating-a-new-instance-in-the-draft-state"></a>

#### Definição de `Post` e criação de uma instância

Vamos começar a implementação da biblioteca! Sabemos que precisamos de uma
struct pública `Post` que armazene algum conteúdo, então começaremos com a
definição da struct e de uma função pública associada `new` para criar uma
instância de `Post`, como mostra a Listagem 18-12. Também criaremos uma trait
privada `State` que definirá o comportamento que todos os objetos de estado de
um `Post` devem ter.

Então, `Post` conterá um objeto de trait do tipo `Box<dyn State>` dentro de um
`Option<T>` em um campo privado chamado `state` para armazenar o objeto de
estado. Você verá em breve por que o `Option<T>` é necessário.

<Listing number="18-12" file-name="src/lib.rs" caption="Definição de uma struct `Post` e de uma função `new` que cria uma nova instância de `Post`, de uma trait `State` e de uma struct `Draft`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-12/src/lib.rs}}
```

</Listing>

A trait `State` define o comportamento compartilhado pelos diferentes estados de
uma postagem. Os objetos de estado são `Draft`, `PendingReview` e `Published`, e
todos implementarão a trait `State`. Por enquanto, a trait não tem métodos, e
começaremos definindo apenas o estado `Draft`, pois é nesse estado que queremos
que uma postagem comece.

Quando criamos um novo `Post`, definimos seu campo `state` como um valor `Some`
que contém um `Box`. Esse `Box` aponta para uma nova instância da struct
`Draft`. Isso garante que, sempre que criarmos uma nova instância de `Post`, ela
começará como rascunho. Como o campo `state` de `Post` é privado, não há como
criar um `Post` em nenhum outro estado! Na função `Post::new`, definimos o campo
`content` como uma nova `String` vazia.

#### Armazenamento do texto da publicação

Vimos na Listagem 18-11 que queremos poder chamar um método chamado `add_text` e
passar a ele um `&str` que é então adicionado como conteúdo textual da postagem
de blog. Implementamos isso como um método em vez de expor o campo `content`
como `pub` para que, mais tarde, possamos implementar um método que controle
como os dados do campo `content` são lidos. O método `add_text` é bastante
simples, então vamos adicionar a implementação da Listagem 18-13 ao bloco `impl
Post`.

<Listing number="18-13" file-name="src/lib.rs" caption="Implementação do método `add_text` para adicionar texto ao campo `content` de uma postagem">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-13/src/lib.rs:here}}
```

</Listing>

O método `add_text` recebe uma referência mutável a `self` porque estamos
alterando a instância de `Post` na qual chamamos `add_text`. Em seguida,
chamamos `push_str` na `String` em `content` e passamos o argumento `text` a ser
adicionado ao conteúdo salvo em `content`. Esse comportamento não depende do
estado em que a postagem se encontra, portanto não faz parte do padrão de
estado. O método `add_text` não interage de forma alguma com o campo `state`,
mas faz parte do comportamento ao qual queremos dar suporte.

<!-- Old headings. Do not remove or links may break. -->

<a id="ensuring-the-content-of-a-draft-post-is-empty"></a>

#### Como garantir que o conteúdo de um rascunho de publicação esteja vazio

Mesmo depois de chamarmos `add_text` e adicionarmos algum conteúdo à nossa
postagem, ainda queremos que o método `content` retorne um slice de string vazio
porque a postagem ainda está no estado de rascunho, como mostra o primeiro
`assert_eq!` da Listagem 18-11. Por enquanto, vamos implementar o método
`content` da maneira mais simples que atenda a esse requisito, retornando sempre
um slice de string vazio. Mudaremos isso mais tarde, assim que implementarmos a
possibilidade de mudar o estado de uma postagem para que ela possa ser
publicada. Até agora, as postagens só podem estar no estado de rascunho,
portanto o conteúdo da postagem deve estar sempre vazio. A Listagem 18-14 mostra
essa implementação provisória.

<Listing number="18-14" file-name="src/lib.rs" caption="Adição de uma implementação provisória do método `content` em `Post` que sempre retorna um slice de string vazio">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-14/src/lib.rs:here}}
```

</Listing>

Com a adição desse método `content`, tudo na Listagem 18-11 até o primeiro
`assert_eq!` funciona como pretendido.

<!-- Old headings. Do not remove or links may break. -->

<a id="requesting-a-review-of-the-post-changes-its-state"></a>
<a id="requesting-a-review-changes-the-posts-state"></a>

#### Solicitação de revisão, que altera o estado da publicação

Em seguida, precisamos adicionar a funcionalidade de solicitar uma revisão de
uma postagem, o que deve mudar seu estado de `Draft` para `PendingReview`. A
Listagem 18-15 mostra esse código.

<Listing number="18-15" file-name="src/lib.rs" caption="Implementação de métodos `request_review` em `Post` e na trait `State`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-15/src/lib.rs:here}}
```

</Listing>

Damos a `Post` um método público chamado `request_review` que receberá uma
referência mutável a `self`. Em seguida, chamamos um método interno
`request_review` no estado atual de `Post`, e esse segundo método
`request_review` consome o estado atual e retorna um novo estado.

Adicionamos o método `request_review` à trait `State`. Todos os tipos que
implementam a trait agora precisarão implementar o método `request_review`.
Observe que, em vez de termos `self`, `&self` ou `&mut self` como primeiro
parâmetro do método, temos `self: Box<Self>`. Essa sintaxe significa que o
método só é válido quando chamado em um `Box` que contém o tipo. Essa sintaxe
assume o ownership de `Box<Self>`, invalidando o estado antigo para que o valor
do estado de `Post` possa se transformar em um novo estado.

Para consumir o estado antigo, o método `request_review` precisa assumir o
ownership do valor do estado. É aqui que entra o `Option` no campo `state` de
`Post`. Chamamos o método `take` para retirar o valor `Some` do campo `state` e
deixar um `None` em seu lugar, pois o Rust não nos permite ter campos não
preenchidos em structs. Isso nos permite mover o valor de `state` para fora de
`Post` em vez de tomá-lo emprestado. Em seguida, definiremos o valor de `state`
da postagem como o resultado dessa operação.

Precisamos definir `state` como `None` temporariamente em vez de defini-lo
diretamente com código como `self.state = self.state.request_review();` para
obter o ownership do valor de `state`. Isso garante que `Post` não possa usar o
valor antigo de `state` depois de o transformarmos em um novo estado.

O método `request_review` em `Draft` retorna uma nova instância, dentro de uma
caixa, de uma nova struct `PendingReview`, que representa o estado de uma
postagem que aguarda revisão. A struct `PendingReview` também implementa o
método `request_review`, mas não faz nenhuma transformação. Em vez disso,
retorna a si mesma porque, quando solicitamos uma revisão de uma postagem que já
está no estado `PendingReview`, ela deve permanecer no estado `PendingReview`.

Agora podemos começar a ver as vantagens do padrão de estado. O método
`request_review` em `Post` é o mesmo qualquer que seja o valor de `state`. Cada
estado é responsável por suas próprias regras.

Deixaremos o método `content` em `Post` como está, retornando um slice de string
vazio. Agora podemos ter um `Post` tanto no estado `PendingReview` quanto no
estado `Draft`, mas queremos o mesmo comportamento no estado `PendingReview`. A
Listagem 18-11 agora funciona até a segunda chamada a `assert_eq!`!

<!-- Old headings. Do not remove or links may break. -->

<a id="adding-the-approve-method-that-changes-the-behavior-of-content"></a>
<a id="adding-approve-to-change-the-behavior-of-content"></a>

#### Adição de `approve` para mudar o comportamento de `content`

O método `approve` será semelhante ao método `request_review`. Ele definirá
`state` como o valor que o estado atual indica que deve ter quando esse estado
for aprovado, como mostra a Listagem 18-16.

<Listing number="18-16" file-name="src/lib.rs" caption="Implementação do método `approve` em `Post` e na trait `State`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-16/src/lib.rs:here}}
```

</Listing>

Adicionamos o método `approve` à trait `State` e adicionamos uma nova struct que
implementa `State`, o estado `Published`.

De forma semelhante ao funcionamento de `request_review` em `PendingReview`, se
chamarmos o método `approve` em um `Draft`, isso não terá efeito porque
`approve` retornará `self`. Quando chamamos `approve` em `PendingReview`, ele
retorna uma nova instância da struct `Published` dentro de uma caixa. A struct
`Published` implementa a trait `State` e, tanto no método `request_review`
quanto no método `approve`, retorna a si mesma porque a postagem deve permanecer
no estado `Published` nesses casos.

Agora precisamos atualizar o método `content` em `Post`. Queremos que o valor
retornado por `content` dependa do estado atual de `Post`, então faremos com que
`Post` delegue a tarefa a um método `content` definido em seu `state`, como
mostra a Listagem 18-17.

<Listing number="18-17" file-name="src/lib.rs" caption="Atualização do método `content` em `Post` para delegar a tarefa a um método `content` em `State`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-17/src/lib.rs:here}}
```

</Listing>

Como o objetivo é manter todas essas regras dentro das structs que implementam
`State`, chamamos um método `content` no valor em `state` e passamos a instância
da postagem (ou seja, `self`) como argumento. Em seguida, retornamos o valor
retornado pelo uso do método `content` no valor de `state`.

Chamamos o método `as_ref` no `Option` porque queremos uma referência ao valor
dentro do `Option` em vez do ownership do valor. Como `state` é um
`Option<Box<dyn State>>`, quando chamamos `as_ref`, é retornado um
`Option<&Box<dyn
State>>`. Se não chamássemos `as_ref`, obteríamos um erro porque não podemos
mover `state` para fora do `&self` emprestado do parâmetro da função.

Em seguida, chamamos o método `unwrap`, que sabemos que nunca entrará em pânico
porque sabemos que os métodos em `Post` garantem que `state` sempre conterá um
valor `Some` quando esses métodos terminarem. Esse é um dos casos de que falamos
na seção [“Quando você tem mais informações que o
compilador”][more-info-than-rustc]<!-- ignore --> do Capítulo 9, em que sabemos
que um valor `None` nunca é possível, embora o compilador não seja capaz de
entender isso.

Nesse ponto, quando chamarmos `content` no `&Box<dyn State>`, a coerção por
desreferenciação será aplicada ao `&` e ao `Box` de modo que, em última análise,
o método `content` será chamado no tipo que implementa a trait `State`. Isso
significa que precisamos adicionar `content` à definição da trait `State`, e é
aí que colocaremos a lógica para determinar qual conteúdo retornar dependendo do
estado que tivermos, como mostra a Listagem 18-18.

<Listing number="18-18" file-name="src/lib.rs" caption="Adição do método `content` à trait `State`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-18/src/lib.rs:here}}
```

</Listing>

Adicionamos uma implementação padrão para o método `content` que retorna um
slice de string vazio. Isso significa que não precisamos implementar `content`
nas structs `Draft` e `PendingReview`. A struct `Published` sobrescreverá o
método `content` e retornará o valor em `post.content`. Embora seja conveniente,
fazer com que o método `content` em `State` determine o conteúdo de `Post` torna
menos nítida a distinção entre a responsabilidade de `State` e a de `Post`.

Observe que precisamos de anotações de lifetime nesse método, como discutimos no
Capítulo 10. Recebemos uma referência a um `post` como argumento e retornamos
uma referência a parte desse `post`, portanto o lifetime da referência retornada
está relacionado ao lifetime do argumento `post`.

E terminamos, agora toda a Listagem 18-11 funciona! Implementamos o padrão de
estado com as regras do fluxo de trabalho de postagens de blog. A lógica
relacionada às regras fica nos objetos de estado em vez de ficar espalhada por
todo o código de `Post`.

> ### Por que não usar um enum?
>
> Talvez você esteja se perguntando por que não usamos um enum com os diferentes
> estados possíveis de uma postagem como variantes. Essa é certamente uma
> solução possível. Experimente e compare os resultados finais para ver qual
> prefere! Uma desvantagem de usar um enum é que cada lugar que verifica o valor
> do enum precisará de uma expressão `match` ou algo semelhante para tratar
> todas as variantes possíveis. Isso pode se tornar mais repetitivo do que esta
> solução com objetos de trait.

<!-- Old headings. Do not remove or links may break. -->

<a id="trade-offs-of-the-state-pattern"></a>

#### Avaliação do padrão de estado

Mostramos que o Rust é capaz de implementar o padrão de estado orientado a
objetos para encapsular os diferentes tipos de comportamento que uma postagem
deve ter em cada estado. Os métodos em `Post` nada sabem sobre os vários
comportamentos. Devido à maneira como organizamos o código, só precisamos olhar
em um lugar para conhecer as diferentes formas como uma postagem publicada pode
se comportar, a implementação da trait `State` na struct `Published`.

Se criássemos uma implementação alternativa que não usasse o padrão de estado,
poderíamos usar expressões `match` nos métodos em `Post` ou mesmo no código de
`main` que verifica o estado da postagem e muda o comportamento nesses lugares.
Isso significaria que teríamos de olhar em vários lugares para entender todas as
implicações de uma postagem estar no estado de publicada.

Com o padrão de estado, os métodos de `Post` e os lugares em que usamos `Post`
não precisam de expressões `match` e, para adicionar um novo estado, só
precisaríamos adicionar uma nova struct e implementar os métodos da trait nessa
única struct em um único local.

É fácil estender a implementação que usa o padrão de estado para adicionar mais
funcionalidades. Para ver como é simples manter código que usa o padrão de
estado, experimente algumas destas sugestões:

- Adicione um método `reject` que mude o estado da postagem de `PendingReview`
  de volta para `Draft`.
- Exija duas chamadas a `approve` antes que o estado possa ser alterado para
  `Published`.
- Permita que os usuários adicionem conteúdo textual somente quando uma postagem
  estiver no estado `Draft`. Como dica, torne o objeto de estado responsável
  pelo que pode mudar no conteúdo, mas sem lhe atribuir a responsabilidade de
  modificar o `Post`.

Uma desvantagem do padrão de estado é que, como os estados implementam as
transições entre estados, alguns deles ficam acoplados entre si. Se
adicionássemos outro estado entre `PendingReview` e `Published`, como
`Scheduled`, teríamos de mudar o código em `PendingReview` para que passasse a
fazer a transição para `Scheduled`. Daria menos trabalho se `PendingReview` não
precisasse mudar com a adição de um novo estado, mas isso significaria trocar de
padrão de projeto.

Outra desvantagem é que duplicamos parte da lógica. Para eliminar parte da
duplicação, poderíamos tentar criar implementações padrão para os métodos
`request_review` e `approve` na trait `State` que retornassem `self`. No
entanto, isso não funcionaria. Ao usarmos `State` como objeto de trait, a trait
não sabe exatamente qual será o `self` concreto, portanto o tipo de retorno não
é conhecido em tempo de compilação. (Essa é uma das regras de compatibilidade
com dyn mencionadas anteriormente.)

Outros exemplos de duplicação incluem as implementações semelhantes dos métodos
`request_review` e `approve` em `Post`. Ambos os métodos usam `Option::take` com
o campo `state` de `Post` e, se `state` for `Some`, delegam a tarefa à
implementação do mesmo método no valor envolvido e definem o novo valor do campo
`state` como o resultado. Se tivéssemos muitos métodos em `Post` que seguissem
esse padrão, poderíamos considerar definir uma macro para eliminar a repetição
(veja a seção [“Macros”][macros]<!-- ignore --> no Capítulo 20).

Ao implementar o padrão de estado exatamente como é definido para linguagens
orientadas a objetos, não aproveitamos os pontos fortes do Rust tanto quanto
poderíamos. Vamos examinar algumas alterações que podemos fazer no crate `blog`
para transformar estados e transições inválidos em erros de compilação.

### Encoding States and Behavior as Types

Mostraremos como repensar o padrão de estado para obter um conjunto diferente de
vantagens e desvantagens. Em vez de encapsular completamente os estados e as
transições de modo que o código externo não tenha conhecimento deles,
codificaremos os estados em tipos diferentes. Consequentemente, o sistema de
verificação de tipos do Rust impedirá tentativas de usar postagens em rascunho
onde só são permitidas postagens publicadas, emitindo um erro do compilador.

Vamos considerar a primeira parte de `main` na Listagem 18-11:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-11/src/main.rs:here}}
```

</Listing>

Ainda permitimos criar novas postagens no estado de rascunho usando `Post::new`
e adicionar texto ao conteúdo da postagem. Mas, em vez de termos um método
`content` em uma postagem em rascunho que retorne uma string vazia, faremos com
que as postagens em rascunho nem sequer tenham o método `content`. Assim, se
tentarmos obter o conteúdo de uma postagem em rascunho, receberemos um erro do
compilador informando que o método não existe. Como resultado, será impossível
exibirmos acidentalmente o conteúdo de uma postagem em rascunho em produção,
pois esse código nem sequer compilará. A Listagem 18-19 mostra a definição de
uma struct `Post` e de uma struct `DraftPost`, bem como os métodos de cada uma.

<Listing number="18-19" file-name="src/lib.rs" caption="Um `Post` com um método `content` e um `DraftPost` sem um método `content`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-19/src/lib.rs}}
```

</Listing>

Tanto a struct `Post` quanto a struct `DraftPost` têm um campo privado `content`
que armazena o texto da postagem de blog. As structs já não têm o campo `state`
porque estamos transferindo a codificação do estado para os tipos das structs. A
struct `Post` representará uma postagem publicada e tem um método `content` que
retorna o valor de `content`.

Ainda temos uma função `Post::new`, mas, em vez de retornar uma instância de
`Post`, ela retorna uma instância de `DraftPost`. Como `content` é privado e não
há nenhuma função que retorne `Post`, não é possível criar uma instância de
`Post` no momento.

A struct `DraftPost` tem um método `add_text`, portanto podemos adicionar texto
a `content` como antes, mas observe que `DraftPost` não tem um método `content`
definido! Assim, agora o programa garante que todas as postagens comecem como
rascunhos e que o conteúdo das postagens em rascunho não esteja disponível para
exibição. Qualquer tentativa de contornar essas restrições resultará em um erro
do compilador.

<!-- Old headings. Do not remove or links may break. -->

<a id="implementing-transitions-as-transformations-into-different-types"></a>

Então, como obtemos uma postagem publicada? Queremos impor a regra de que uma
postagem em rascunho precisa ser revisada e aprovada antes de poder ser
publicada. Uma postagem no estado de revisão pendente ainda não deve exibir
nenhum conteúdo. Vamos implementar essas restrições adicionando outra struct,
`PendingReviewPost`, definindo o método `request_review` em `DraftPost` para
retornar um `PendingReviewPost` e definindo um método `approve` em
`PendingReviewPost` para retornar um `Post`, como mostra a Listagem 18-20.

<Listing number="18-20" file-name="src/lib.rs" caption="Um `PendingReviewPost` criado ao chamar `request_review` em `DraftPost` e um método `approve` que transforma um `PendingReviewPost` em um `Post` publicado">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-20/src/lib.rs:here}}
```

</Listing>

Os métodos `request_review` e `approve` assumem o ownership de `self`,
consumindo assim as instâncias de `DraftPost` e `PendingReviewPost` e
transformando-as em um `PendingReviewPost` e um `Post` publicado,
respectivamente. Dessa forma, não restará nenhuma instância de `DraftPost`
depois de chamarmos `request_review` nela, e assim por diante. A struct
`PendingReviewPost` não tem um método `content` definido, portanto tentar ler
seu conteúdo resulta em um erro do compilador, como ocorre com `DraftPost`. Como
a única maneira de obter uma instância publicada de `Post` que de fato tenha um
método `content` definido é chamar o método `approve` em um `PendingReviewPost`,
e a única maneira de obter um `PendingReviewPost` é chamar o método
`request_review` em um `DraftPost`, agora codificamos o fluxo de trabalho de
postagens de blog no sistema de tipos.

Mas também precisamos fazer algumas pequenas alterações em `main`. Os métodos
`request_review` e `approve` retornam novas instâncias em vez de modificar a
struct em que são chamados, portanto precisamos adicionar mais atribuições com
sombreamento usando `let post =` para salvar as instâncias retornadas. Também
não podemos ter as asserções de que o conteúdo das postagens em rascunho e com
revisão pendente é uma string vazia, nem precisamos delas. Já não podemos
compilar código que tente usar o conteúdo de postagens nesses estados. A
Listagem 18-21 mostra o código atualizado em `main`.

<Listing number="18-21" file-name="src/main.rs" caption="Modificações em `main` para usar a nova implementação do fluxo de trabalho de postagens de blog">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-21/src/main.rs}}
```

</Listing>

As alterações que precisamos fazer em `main` para reatribuir `post` significam
que essa implementação já não segue exatamente o padrão de estado orientado a
objetos. As transformações entre os estados já não estão inteiramente
encapsuladas na implementação de `Post`. No entanto, o que ganhamos é que
estados inválidos agora são impossíveis graças ao sistema de tipos e à
verificação de tipos que ocorre em tempo de compilação! Isso garante que certos
bugs, como a exibição do conteúdo de uma postagem não publicada, sejam
descobertos antes de chegarem à produção.

Experimente as tarefas sugeridas no início desta seção no crate `blog` tal como
está após a Listagem 18-21 para ver o que acha do projeto desta versão do
código. Observe que algumas das tarefas talvez já estejam concluídas neste
projeto.

Vimos que, embora o Rust seja capaz de implementar padrões de projeto orientados
a objetos, outros padrões, como codificar o estado no sistema de tipos, também
estão disponíveis em Rust. Esses padrões têm diferentes vantagens e
desvantagens. Embora você talvez conheça muito bem os padrões orientados a
objetos, repensar o problema para aproveitar os recursos do Rust pode trazer
benefícios, como evitar alguns bugs em tempo de compilação. Os padrões
orientados a objetos nem sempre serão a melhor solução em Rust devido a certos
recursos, como o ownership, que as linguagens orientadas a objetos não têm.

## Resumo

Independentemente de você considerar o Rust uma linguagem orientada a objetos
depois de ler este capítulo, agora sabe que pode usar objetos de trait para
obter alguns recursos de orientação a objetos em Rust. O despacho dinâmico pode
dar certa flexibilidade ao seu código em troca de um pouco de desempenho em
tempo de execução. Você pode usar essa flexibilidade para implementar padrões
orientados a objetos que podem facilitar a manutenção de seu código. O Rust
também tem outros recursos, como o ownership, que as linguagens orientadas a
objetos não têm. Um padrão orientado a objetos nem sempre será a melhor maneira
de aproveitar os pontos fortes do Rust, mas é uma opção disponível.

A seguir, examinaremos os padrões, outro dos recursos do Rust que possibilitam
grande flexibilidade. Já os examinamos brevemente ao longo do livro, mas ainda
não vimos todo o seu potencial. Vamos lá!

[more-info-than-rustc]: ch09-03-to-panic-or-not-to-panic.html#cases-in-which-you-have-more-information-than-the-compiler
[macros]: ch20-05-macros.html#macros
