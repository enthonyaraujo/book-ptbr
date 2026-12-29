<!-- Old headings. Do not remove or links may break. -->

<a id="digging-into-the-traits-for-async"></a>

## Um olhar mais atento às traits para programação assíncrona

Ao longo do capítulo, usamos as traits `Future`, `Stream` e `StreamExt` de
várias maneiras. Até aqui, porém, evitamos entrar muito nos detalhes de como
funcionam ou de como se encaixam, o que na maioria das vezes é suficiente para
seu trabalho diário com Rust. Às vezes, porém, você encontrará situações em que
precisará entender mais alguns detalhes dessas traits, juntamente com o tipo
`Pin` e a trait `Unpin`. Nesta seção, vamos nos aprofundar apenas o suficiente
para ajudar nesses cenários, deixando ainda a análise _realmente_ aprofundada
para outras fontes de documentação.

<!-- Old headings. Do not remove or links may break. -->

<a id="future"></a>

### A trait `Future`

Vamos começar examinando mais de perto como funciona a trait `Future`. Veja como
o Rust a define:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

Essa definição de trait inclui vários tipos novos e também um pouco de sintaxe
que ainda não vimos, então vamos percorrê-la parte por parte.

Primeiro, em `Future`, o tipo associado `Output` indica o valor em que o future
se resolve. Isso é análogo ao tipo associado `Item` da trait `Iterator`.
Segundo, `Future` tem o método `poll`, que recebe uma referência especial `Pin`
para seu parâmetro `self` e uma referência mutável a um tipo `Context` e retorna
um `Poll<Self::Output>`. Falaremos mais sobre `Pin` e `Context` em instantes.
Por enquanto, vamos nos concentrar no que o método retorna, o tipo `Poll`:

```rust
pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

Esse tipo `Poll` é semelhante a um `Option`. Ele tem uma variante que contém um
valor, `Ready(T)`, e uma que não contém, `Pending`. No entanto, `Poll` significa
algo bem diferente de `Option`! A variante `Pending` indica que o future ainda
tem trabalho a fazer, de modo que quem o chamou precisará verificar novamente
mais tarde. A variante `Ready` indica que o `Future` terminou seu trabalho e o
valor `T` está disponível.

> Note: É raro precisar chamar `poll` diretamente, mas, se precisar, tenha em
> mente que, com a maioria dos futures, quem faz a chamada não deve chamar
> `poll` de novo depois que o future retornar `Ready`. Muitos futures
> entrarão em pânico se forem consultados novamente depois de ficarem
> prontos. Os futures que podem ser consultados novamente com segurança
> indicarão isso explicitamente em sua documentação. Esse comportamento é
> semelhante ao de `Iterator::next`.

Quando você vê código que usa `await`, internamente o Rust o compila em código
que chama `poll`. Se voltar à Listagem 17-4, em que imprimimos o título da
página de uma única URL assim que o future se resolveu, o Rust a compila em algo
mais ou menos (embora não exatamente) assim:

```rust,ignore
match page_title(url).poll() {
    Ready(page_title) => match page_title {
        Some(title) => println!("The title for {url} was {title}"),
        None => println!("{url} had no title"),
    }
    Pending => {
        // But what goes here?
    }
}
```

O que devemos fazer quando o future ainda está em `Pending`? Precisamos de
alguma forma de tentar de novo, e de novo, e de novo, até que o future
finalmente esteja pronto. Em outras palavras, precisamos de um laço:

```rust,ignore
let mut page_title_fut = page_title(url);
loop {
    match page_title_fut.poll() {
        Ready(value) => match page_title {
            Some(title) => println!("The title for {url} was {title}"),
            None => println!("{url} had no title"),
        }
        Pending => {
            // continue
        }
    }
}
```

No entanto, se o Rust compilasse isso exatamente nesse código, cada `await`
seria bloqueante, exatamente o oposto do que pretendíamos! Em vez disso, o Rust
garante que o laço possa passar o controle a algo que possa pausar o trabalho
nesse future para trabalhar em outros futures e depois verificar este novamente
mais tarde. Como vimos, esse algo é um runtime assíncrono, e esse trabalho de
escalonamento e coordenação é uma de suas principais funções.

Na seção [“Envio de dados entre duas tarefas usando passagem de
mensagens”][message-passing]<!-- ignore -->, descrevemos a espera por `rx.recv`.
A chamada a `recv` retorna um future, e aguardá-lo faz com que ele seja
consultado. Observamos que um runtime pausa o future até que ele esteja pronto
com `Some(message)` ou com `None` quando o canal se fecha. Com nosso
entendimento mais profundo da trait `Future` e, especificamente, de
`Future::poll`, podemos ver como isso funciona. O runtime sabe que o future não
está pronto quando ele retorna `Poll::Pending`. Por outro lado, o runtime sabe
que o future _está_ pronto e o faz avançar quando `poll` retorna
`Poll::Ready(Some(message))` ou `Poll::Ready(None)`.

Os detalhes exatos de como um runtime faz isso estão além do escopo deste livro,
mas o essencial é entender o funcionamento básico dos futures. Um runtime
_consulta_ cada future pelo qual é responsável, voltando a colocá-lo em repouso
quando ele ainda não está pronto.

<!-- Old headings. Do not remove or links may break. -->

<a id="pinning-and-the-pin-and-unpin-traits"></a>
<a id="the-pin-and-unpin-traits"></a>

### O tipo `Pin` e a trait `Unpin`

Na Listagem 17-13, usamos a macro `trpl::join!` para aguardar três futures. No
entanto, é comum ter uma coleção, como um vetor, contendo um número de futures
que só será conhecido em tempo de execução. Vamos alterar a Listagem 17-13 para
o código da Listagem 17-23, que coloca os três futures em um vetor e chama a
função `trpl::join_all` em vez da macro e que ainda não compila.

<Listing number="17-23" caption="Espera pelos futures de uma coleção"  file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-23/src/main.rs:here}}
```

</Listing>

Colocamos cada future dentro de um `Box` para transformá-los em _objetos de
trait_, como fizemos na seção “Retorno de erros de `run`” do Capítulo 12.
(Abordaremos os objetos de trait em detalhes no Capítulo 18.) O uso de objetos
de trait nos permite tratar cada um dos futures anônimos produzidos por esses
tipos como sendo do mesmo tipo, pois todos implementam a trait `Future`.

Isso pode surpreender. Afinal, nenhum dos blocos assíncronos retorna algo,
portanto cada um produz um `Future<Output = ()>`. Lembre-se, porém, de que
`Future` é uma trait e de que o compilador cria um enum único para cada bloco
assíncrono, mesmo quando eles têm tipos de saída idênticos. Assim como não se
pode colocar duas structs diferentes escritas à mão em um `Vec`, não se pode
misturar enums gerados pelo compilador.

Em seguida, passamos a coleção de futures à função `trpl::join_all` e aguardamos
o resultado. No entanto, isso não compila. Aqui está a parte relevante das
mensagens de erro.

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-23
cargo build
copy *only* the final `error` block from the errors
-->

```text
error[E0277]: `dyn Future<Output = ()>` cannot be unpinned
  --> src/main.rs:48:33
   |
48 |         trpl::join_all(futures).await;
   |                                 ^^^^^ the trait `Unpin` is not implemented for `dyn Future<Output = ()>`
   |
   = note: consider using the `pin!` macro
           consider using `Box::pin` if you need to access the pinned value outside of the current scope
   = note: required for `Box<dyn Future<Output = ()>>` to implement `Future`
note: required by a bound in `futures_util::future::join_all::JoinAll`
  --> file:///home/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/futures-util-0.3.30/src/future/join_all.rs:29:8
   |
27 | pub struct JoinAll<F>
   |            ------- required by a bound in this struct
28 | where
29 |     F: Future,
   |        ^^^^^^ required by this bound in `JoinAll`
```

A nota nessa mensagem de erro nos diz que devemos usar a macro `pin!` para
_fixar_ os valores, o que significa colocá-los dentro do tipo `Pin`, que garante
que os valores não sejam movidos na memória. A mensagem de erro diz que a
fixação é necessária porque `dyn Future<Output = ()>` precisa implementar a
trait `Unpin` e atualmente não a implementa.

A função `trpl::join_all` retorna uma struct chamada `JoinAll`. Essa struct é
genérica em relação a um tipo `F`, que tem a restrição de implementar a trait
`Future`. Aguardar um future diretamente com `await` fixa o future
implicitamente. É por isso que não precisamos usar `pin!` em todo lugar em que
queremos aguardar futures.

No entanto, aqui não estamos aguardando um future diretamente. Em vez disso,
construímos um novo future, JoinAll, passando uma coleção de futures à função
`join_all`. A assinatura de `join_all` exige que todos os tipos dos itens da
coleção implementem a trait `Future`, e `Box<T>` só implementa `Future` se o `T`
que ele envolve for um future que implementa a trait `Unpin`.

É muita coisa para assimilar! Para entender isso de fato, vamos nos aprofundar
um pouco mais em como a trait `Future` realmente funciona, em particular no que
diz respeito à fixação. Veja novamente a definição da trait `Future`:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    // Required method
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

O parâmetro `cx` e seu tipo `Context` são a chave para entender como um runtime
sabe de fato quando verificar determinado future sem deixar de usar a avaliação
preguiçosa. Mais uma vez, os detalhes de como isso funciona estão além do escopo
deste capítulo e, em geral, você só precisa pensar nisso ao escrever uma
implementação personalizada de `Future`. Vamos nos concentrar no tipo de `self`,
pois esta é a primeira vez que vemos um método em que `self` tem uma anotação de
tipo. Uma anotação de tipo para `self` funciona como as anotações de tipo para
outros parâmetros de função, mas com duas diferenças fundamentais:

- Ela informa ao Rust de que tipo `self` deve ser para que o método possa ser
  chamado.
- Não pode ser qualquer tipo. As opções se restringem ao tipo no qual o método é
  implementado, a uma referência ou ponteiro inteligente para esse tipo ou a um
  `Pin` que envolve uma referência a esse tipo.

Veremos mais sobre essa sintaxe no [Capítulo 18][ch-18]<!-- ignore -->. Por
enquanto, basta saber que, se quisermos consultar um future para verificar se
está em `Pending` ou `Ready(Output)`, precisamos de uma referência mutável ao
tipo envolvida em `Pin`.

`Pin` é um invólucro para tipos semelhantes a ponteiros, como `&`, `&mut`, `Box`
e `Rc`. (Tecnicamente, `Pin` funciona com tipos que implementam as traits
`Deref` ou `DerefMut`, mas na prática isso equivale a trabalhar apenas com
referências e ponteiros inteligentes.) O próprio `Pin` não é um ponteiro e não
tem nenhum comportamento próprio como `Rc` e `Arc` têm com a contagem de
referências. É puramente uma ferramenta que o compilador pode usar para impor
restrições ao uso de ponteiros.

Lembrar que `await` é implementado em termos de chamadas a `poll` começa a
explicar a mensagem de erro que vimos antes, mas ela falava de `Unpin`, e não de
`Pin`. Então, qual é exatamente a relação entre `Pin` e `Unpin`, e por que
`Future` precisa que `self` esteja em um tipo `Pin` para chamar `poll`?

Lembre-se de que, como vimos anteriormente neste capítulo, uma série de pontos
de espera em um future é compilada em uma máquina de estados, e o compilador
garante que essa máquina de estados siga todas as regras normais do Rust
relativas à segurança, incluindo empréstimo e ownership. Para que isso funcione,
o Rust examina quais dados são necessários entre um ponto de espera e o ponto de
espera seguinte ou o fim do bloco assíncrono. Em seguida, cria uma variante
correspondente na máquina de estados compilada. Cada variante obtém o acesso de
que precisa aos dados que serão usados naquela seção do código-fonte, seja
assumindo o ownership desses dados ou obtendo uma referência mutável ou imutável
a eles.

Até aqui, tudo bem. Se cometermos algum erro quanto ao ownership ou às
referências em determinado bloco assíncrono, o verificador de empréstimos nos
avisará. Quando queremos mover o future que corresponde a esse bloco, por
exemplo, para dentro de um `Vec` a ser passado a `join_all`, as coisas se
complicam.

Quando movemos um future, seja inserindo-o em uma estrutura de dados a ser usada
como iterador com `join_all` ou retornando-o de uma função, isso significa, na
verdade, mover a máquina de estados que o Rust cria para nós. E, ao contrário da
maioria dos outros tipos em Rust, os futures que o Rust cria para blocos
assíncronos podem acabar com referências a si mesmos nos campos de qualquer uma
das variantes, como mostra a ilustração simplificada da Figura 17-4.

<figure>

<img alt="Tabela de uma coluna e três linhas representando um future, fut1, que tem os valores de dados 0 e 1 nas duas primeiras linhas e uma seta que aponta da terceira linha de volta para a segunda, representando uma referência interna no future." src="img/trpl17-04.svg" class="center" />

<figcaption>Figura 17-4: Um tipo de dados autorreferencial</figcaption>

</figure>

Por padrão, porém, é inseguro mover qualquer objeto que contenha uma referência
a si mesmo, pois as referências sempre apontam para o endereço de memória real
daquilo a que se referem (veja a Figura 17-5). Se você mover a própria estrutura
de dados, essas referências internas continuarão apontando para o local antigo.
No entanto, esse local de memória agora é inválido. Por um lado, seu valor não
será atualizado quando você fizer alterações na estrutura de dados. Por outro, e
o que é mais importante, o computador agora está livre para reutilizar essa
memória para outros fins! Você pode acabar lendo dados sem relação alguma com os
originais mais tarde.

<figure>

<img alt="Duas tabelas que representam dois futures, fut1 e fut2, cada uma com uma coluna e três linhas, representando o resultado de mover um future de fut1 para fut2. A primeira, fut1, aparece em cinza, com um ponto de interrogação em cada índice, representando memória de conteúdo desconhecido. A segunda, fut2, tem 0 e 1 na primeira e na segunda linha e uma seta que aponta de sua terceira linha de volta para a segunda linha de fut1, representando um ponteiro que faz referência ao local antigo do future na memória antes de ele ser movido." src="img/trpl17-05.svg" class="center" />

<figcaption>Figura 17-5: O resultado inseguro de mover um tipo de dados autorreferencial</figcaption>

</figure>

Em teoria, o compilador do Rust poderia tentar atualizar todas as referências a
um objeto sempre que ele fosse movido, mas isso poderia impor um grande custo de
desempenho, especialmente se fosse necessário atualizar toda uma rede de
referências. Se, em vez disso, pudéssemos garantir que a estrutura de dados em
questão _não se movesse na memória_, não precisaríamos atualizar nenhuma
referência. É exatamente para isso que serve o verificador de empréstimos do
Rust. Em código seguro, ele impede que você mova qualquer item para o qual
exista uma referência ativa.

`Pin` se baseia nisso para nos dar exatamente a garantia de que precisamos.
Quando _fixamos_ um valor envolvendo um ponteiro para esse valor em `Pin`, ele
não pode mais se mover. Assim, se você tem um `Pin<Box<SomeType>>`, na verdade
fixa o valor `SomeType`, e _não_ o ponteiro `Box`. A Figura 17-6 ilustra esse
processo.

<figure>

<img alt="Três caixas dispostas lado a lado. A primeira tem o rótulo “Pin”, a segunda, “b1”, e a terceira, “pinned”. Dentro de “pinned” há uma tabela de uma única coluna com o rótulo “fut”, que representa um future com células para cada parte da estrutura de dados. Sua primeira célula tem o valor “0”, da segunda sai uma seta que aponta para a quarta e última célula, que contém o valor “1”, e a terceira célula tem linhas tracejadas e reticências para indicar que a estrutura de dados pode ter outras partes. Como um todo, a tabela “fut” representa um future autorreferencial. Uma seta sai da caixa com o rótulo “Pin”, passa pela caixa com o rótulo “b1” e termina dentro da caixa “pinned”, na tabela “fut”." src="img/trpl17-06.svg" class="center" />

<figcaption>Figura 17-6: Fixação de um `Box` que aponta para um tipo de future autorreferencial</figcaption>

</figure>

Na verdade, o ponteiro `Box` ainda pode se mover livremente. Lembre-se de que o
que nos interessa é garantir que os dados que são, em última análise, o alvo da
referência permaneçam no lugar. Se um ponteiro se move, _mas os dados para os
quais ele aponta_ ficam no mesmo lugar, como na Figura 17-7, não há nenhum
problema em potencial. (Como exercício independente, consulte a documentação dos
tipos e do módulo `std::pin` e tente descobrir como faria isso com um `Pin`
envolvendo um `Box`.) O essencial é que o próprio tipo autorreferencial não pode
se mover, pois continua fixado.

<figure>

<img alt="Quatro caixas dispostas em aproximadamente três colunas, idênticas às do diagrama anterior, com uma alteração na segunda coluna. Agora há duas caixas na segunda coluna, com os rótulos “b1” e “b2”, “b1” aparece em cinza e a seta que sai de “Pin” passa por “b2” em vez de “b1”, indicando que o ponteiro se moveu de “b1” para “b2”, mas que os dados em “pinned” não se moveram." src="img/trpl17-07.svg" class="center" />

<figcaption>Figura 17-7: Movimentação de um `Box` que aponta para um tipo de future autorreferencial</figcaption>

</figure>

No entanto, é perfeitamente seguro mover a maioria dos tipos, mesmo que estejam
por trás de um ponteiro `Pin`. Só precisamos pensar na fixação quando os itens
têm referências internas. Valores primitivos como números e booleanos são
seguros porque obviamente não têm referências internas. A maioria dos tipos com
que você normalmente trabalha em Rust também não as tem. Você pode mover um
`Vec`, por exemplo, sem se preocupar. Pelo que vimos até aqui, se tivesse um
`Pin<Vec<String>>`, você teria de fazer tudo por meio das APIs seguras, mas
restritivas, fornecidas por `Pin`, embora seja sempre seguro mover um
`Vec<String>` se não houver outras referências a ele. Precisamos de uma forma de
dizer ao compilador que não há problema em mover itens em casos como esse, e é
aí que entra `Unpin`.

`Unpin` é uma trait marcadora, semelhante às traits `Send` e `Sync` que vimos no
Capítulo 16, e portanto não tem funcionalidade própria. As traits marcadoras
existem apenas para informar ao compilador que é seguro usar o tipo que
implementa determinada trait em um contexto particular. `Unpin` informa ao
compilador que determinado tipo _não_ precisa manter nenhuma garantia quanto à
possibilidade de mover com segurança o valor em questão.

<!--
  The inline `<code>` in the next block is to allow the inline `<em>` inside it,
  matching what NoStarch does style-wise, and emphasizing within the text here
  that it is something distinct from a normal type.
-->

Assim como ocorre com `Send` e `Sync`, o compilador implementa `Unpin`
automaticamente para todos os tipos para os quais consegue provar que isso é
seguro. Um caso especial, mais uma vez semelhante ao de `Send` e `Sync`, é
aquele em que `Unpin` _não_ é implementada para um tipo. A notação para isso é
<code>impl !Unpin for <em>SomeType</em></code>, em que
<code><em>SomeType</em></code> é o nome de um tipo que _precisa_ manter essas
garantias para ser seguro sempre que um ponteiro para esse tipo for usado em um
`Pin`.

Em outras palavras, há duas coisas a ter em mente sobre a relação entre `Pin` e
`Unpin`. Primeiro, `Unpin` é o caso “normal”, e `!Unpin` é o caso especial.
Segundo, o fato de um tipo implementar `Unpin` ou `!Unpin` _só_ importa quando
você está usando um ponteiro fixado para esse tipo, como <code>Pin<&mut
<em>SomeType</em>></code>.

Para tornar isso concreto, pense em uma `String`. Ela tem um comprimento e os
caracteres Unicode que a compõem. Podemos envolver uma `String` em `Pin`, como
se vê na Figura 17-8. No entanto, `String` implementa `Unpin` automaticamente,
assim como a maioria dos outros tipos em Rust.

<figure>

<img alt="Uma caixa com o rótulo “Pin” à esquerda, da qual sai uma seta para uma caixa com o rótulo “String” à direita. A caixa “String” contém o dado 5usize, representando o comprimento da string, e as letras “h”, “e”, “l”, “l” e “o”, representando os caracteres da string “hello” armazenada nessa instância de String. Um retângulo pontilhado envolve a caixa “String” e seu rótulo, mas não a caixa “Pin”." src="img/trpl17-08.svg" class="center" />

<figcaption>Figura 17-8: Fixação de uma `String`. A linha pontilhada indica que a `String` implementa a trait `Unpin` e, portanto, não está fixada</figcaption>

</figure>

Como resultado, podemos fazer coisas que seriam proibidas se `String`
implementasse `!Unpin` em vez disso, como substituir uma string por outra
exatamente no mesmo local da memória, como na Figura 17-9. Isso não viola o
contrato de `Pin`, pois `String` não tem referências internas que tornem
inseguro movê-la. É precisamente por isso que ela implementa `Unpin` em vez de
`!Unpin`.

<figure>

<img alt="Os mesmos dados da string “hello” do exemplo anterior, agora com o rótulo “s1” e em cinza. A caixa “Pin” do exemplo anterior agora aponta para outra instância de String, que tem o rótulo “s2”, é válida, tem comprimento de 7usize e contém os caracteres da string “goodbye”. Um retângulo pontilhado envolve s2 porque ela também implementa a trait Unpin." src="img/trpl17-09.svg" class="center" />

<figcaption>Figura 17-9: Substituição da `String` por uma `String` inteiramente diferente na memória</figcaption>

</figure>

Agora sabemos o suficiente para entender os erros relatados para aquela chamada
a `join_all` da Listagem 17-23. Originalmente, tentamos mover os futures
produzidos por blocos assíncronos para um `Vec<Box<dyn Future<Output = ()>>>`,
mas, como vimos, esses futures podem ter referências internas, portanto não
implementam `Unpin` automaticamente. Depois de fixá-los, podemos passar o tipo
`Pin` resultante para o `Vec`, com a certeza de que os dados subjacentes nos
futures _não_ serão movidos. A Listagem 17-24 mostra como corrigir o código
chamando a macro `pin!` onde cada um dos três futures é definido e ajustando o
tipo do objeto de trait.

<Listing number="17-24" caption="Fixação dos futures para permitir movê-los para dentro do vetor">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-24/src/main.rs:here}}
```

</Listing>

Agora esse exemplo compila e é executado, e poderíamos adicionar futures ao
vetor ou removê-los dele em tempo de execução e juntar todos eles.

`Pin` e `Unpin` são importantes principalmente para criar bibliotecas de nível
mais baixo ou quando você está criando o próprio runtime, mais do que para o
código Rust do dia a dia. No entanto, quando vir essas traits em mensagens de
erro, agora você terá uma ideia melhor de como corrigir seu código!

> Note: Essa combinação de `Pin` e `Unpin` possibilita implementar com segurança
> em Rust toda uma classe de tipos complexos que, de outra forma, seriam
> um desafio por serem autorreferenciais. Hoje em dia, os tipos que exigem
> `Pin` aparecem com mais frequência na programação assíncrona em Rust,
> mas de vez em quando você também poderá vê-los em outros contextos.
>
> Os detalhes de como `Pin` e `Unpin` funcionam e as regras que precisam
> respeitar são abordados extensamente na documentação da API de `std::pin`,
> portanto, se você tiver interesse em aprender mais, esse é um ótimo ponto de
> partida.
>
> Se quiser entender com ainda mais detalhes como as coisas funcionam
> internamente, consulte os Capítulos [2][under-the-hood]<!-- ignore --> e
> [4][pinning]<!-- ignore --> de [_Asynchronous Programming in
> Rust_][async-book].

### A trait `Stream`

Agora que você tem uma compreensão mais profunda das traits `Future`, `Pin` e
`Unpin`, podemos voltar nossa atenção para a trait `Stream`. Como aprendeu
anteriormente neste capítulo, os streams são semelhantes a iteradores
assíncronos. Ao contrário de `Iterator` e `Future`, porém, `Stream` ainda não
tem uma definição na biblioteca padrão no momento da redação deste texto, mas
_existe_ uma definição muito comum do crate `futures` usada em todo o
ecossistema.

Vamos rever as definições das traits `Iterator` e `Future` antes de examinar
como uma trait `Stream` poderia reuni-las. De `Iterator`, temos a ideia de uma
sequência, pois seu método `next` fornece um `Option<Self::Item>`. De `Future`,
temos a ideia de algo que fica pronto com o tempo, pois seu método `poll`
fornece um `Poll<Self::Output>`. Para representar uma sequência de itens que
ficam prontos ao longo do tempo, definimos uma trait `Stream` que reúne essas
características:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

trait Stream {
    type Item;

    fn poll_next(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>
    ) -> Poll<Option<Self::Item>>;
}
```

A trait `Stream` define um tipo associado chamado `Item` para o tipo dos itens
produzidos pelo stream. Isso é semelhante a `Iterator`, em que pode haver de
zero a muitos itens, e diferente de `Future`, em que há sempre um único
`Output`, mesmo que seja o tipo unitário `()`.

`Stream` também define um método para obter esses itens. Nós o chamamos de
`poll_next` para deixar claro que ele faz consultas da mesma maneira que
`Future::poll` e produz uma sequência de itens da mesma maneira que
`Iterator::next`. Seu tipo de retorno combina `Poll` com `Option`. O tipo
externo é `Poll`, pois é preciso verificar se está pronto, assim como em um
future. O tipo interno é `Option`, pois precisa sinalizar se há mais mensagens,
assim como um iterador.

É provável que algo muito semelhante a essa definição acabe fazendo parte da
biblioteca padrão do Rust. Enquanto isso, ela faz parte do conjunto de
ferramentas da maioria dos runtimes, portanto você pode contar com ela, e tudo o
que abordaremos a seguir deve se aplicar de modo geral!

Nos exemplos que vimos na seção [“Streams: futures em sequência”][streams]<!--
ignore -->, porém, não usamos `poll_next` _nem_ `Stream`, e sim `next` e
`StreamExt`. É claro que _poderíamos_ trabalhar diretamente com a API de
`poll_next` escrevendo à mão nossas próprias máquinas de estados de `Stream`,
assim como _poderíamos_ trabalhar com futures diretamente por meio de seu método
`poll`. No entanto, é muito mais agradável usar `await`, e a trait `StreamExt`
fornece o método `next` para que possamos fazer exatamente isso:

```rust
{{#rustdoc_include ../listings/ch17-async-await/no-listing-stream-ext/src/lib.rs:here}}
```

<!--
TODO: update this if/when tokio/etc. update their MSRV and switch to using async functions
in traits, since the lack thereof is the reason they do not yet have this.
-->

> Note: A definição real que usamos anteriormente neste capítulo é ligeiramente
> diferente desta, pois dá suporte a versões do Rust que ainda não
> permitiam usar funções assíncronas em traits. Como resultado, ela tem a
> seguinte forma:
>
> ```rust,ignore
> fn next(&mut self) -> Next<'_, Self> where Self: Unpin;
> ```
>
> Esse tipo `Next` é uma `struct` que implementa `Future` e nos permite nomear o
> lifetime da referência a `self` com `Next<'_, Self>`, para que `await` possa
> funcionar com esse método.

A trait `StreamExt` também é onde ficam todos os métodos interessantes
disponíveis para uso com streams. `StreamExt` é implementada automaticamente
para todo tipo que implementa `Stream`, mas essas traits são definidas
separadamente para permitir que a comunidade faça ajustes sucessivos nas APIs de
conveniência sem afetar a trait fundamental.

Na versão de `StreamExt` usada no crate `trpl`, a trait, além de definir o
método `next`, também fornece uma implementação padrão de `next` que trata
corretamente dos detalhes da chamada a `Stream::poll_next`. Isso significa que,
mesmo quando precisar escrever seu próprio tipo de dados de stream, você _só_
terá de implementar `Stream`, e então qualquer pessoa que usar seu tipo de dados
poderá usar automaticamente `StreamExt` e seus métodos com ele.

Isso é tudo o que abordaremos sobre os detalhes de nível mais baixo dessas
traits. Para concluir, vamos considerar como futures (incluindo streams),
tarefas e threads se encaixam!

[message-passing]: ch17-02-concurrency-with-async.md#sending-data-between-two-tasks-using-message-passing
[ch-18]: ch18-00-oop.html
[async-book]: https://rust-lang.github.io/async-book/
[under-the-hood]: https://rust-lang.github.io/async-book/02_execution/01_chapter.html
[pinning]: https://rust-lang.github.io/async-book/04_pinning/01_chapter.html
[first-async]: ch17-01-futures-and-syntax.html#our-first-async-program
[any-number-futures]: ch17-03-more-futures.html#working-with-any-number-of-futures
[streams]: ch17-04-streams.html
