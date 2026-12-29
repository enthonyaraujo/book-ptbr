## Futures e a sintaxe async

Os elementos fundamentais da programação assíncrona em Rust são os _futures_ e
as palavras-chave `async` e `await` do Rust.

Um _future_ é um valor que talvez não esteja pronto agora, mas que ficará pronto
em algum momento no futuro. (Esse mesmo conceito aparece em muitas linguagens,
às vezes com outros nomes, como _task_ ou _promise_.) O Rust oferece uma trait
`Future` como base para que diferentes operações assíncronas possam ser
implementadas com estruturas de dados diferentes, mas com uma interface comum.
Em Rust, futures são tipos que implementam a trait `Future`. Cada future mantém
suas próprias informações sobre o progresso alcançado e o que significa estar
“pronto”.

Você pode aplicar a palavra-chave `async` a blocos e funções para especificar
que eles podem ser interrompidos e retomados. Dentro de um bloco assíncrono ou
de uma função assíncrona, você pode usar a palavra-chave `await` para _aguardar
um future_ (ou seja, esperar que ele fique pronto). Qualquer ponto em que você
aguarde um future dentro de um bloco ou função assíncrona é um possível ponto de
pausa e retomada desse bloco ou função. O processo de consultar um future para
ver se seu valor já está disponível é chamado de _polling_.

Algumas outras linguagens, como C# e JavaScript, também usam as palavras-chave
`async` e `await` para programação assíncrona. Se você conhece essas linguagens,
talvez perceba algumas diferenças significativas na forma como o Rust trata a
sintaxe. E há um bom motivo para isso, como veremos!

Ao escrever código assíncrono em Rust, usamos as palavras-chave `async` e
`await` na maior parte do tempo. O Rust as compila em código equivalente que usa
a trait `Future`, assim como compila laços `for` em código equivalente que usa a
trait `Iterator`. Como o Rust oferece a trait `Future`, porém, você também pode
implementá-la para seus próprios tipos de dados quando precisar. Muitas das
funções que veremos ao longo deste capítulo retornam tipos com suas próprias
implementações de `Future`. Voltaremos à definição da trait no fim do capítulo e
nos aprofundaremos em seu funcionamento, mas esses detalhes já bastam para
seguirmos em frente.

Tudo isso pode parecer um pouco abstrato, então vamos escrever nosso primeiro
programa assíncrono, um pequeno extrator de dados da web. Passaremos duas URLs
pela linha de comando, buscaremos o conteúdo de ambas de forma concorrente e
retornaremos o resultado da que terminar primeiro. Este exemplo terá bastante
sintaxe nova, mas não se preocupe, pois explicaremos tudo o que você precisa
saber à medida que avançarmos.

## Our First Async Program

Para manter o foco deste capítulo no aprendizado da programação assíncrona sem
precisarmos lidar com várias partes do ecossistema, criamos o crate `trpl`
(`trpl` é a abreviação de “The Rust Programming Language”). Ele reexporta todos
os tipos, traits e funções de que você precisará, principalmente dos crates
[`futures`][futures-crate]<!-- ignore --> e [`tokio`][tokio]<!-- ignore -->. O
crate `futures` é um espaço oficial de experimentação do Rust para código
assíncrono e foi lá, de fato, que se projetou originalmente a trait `Future`. O
Tokio é o runtime assíncrono mais usado em Rust hoje, especialmente para
aplicações web. Há outros excelentes runtimes disponíveis, que podem ser mais
adequados a seus objetivos. Usamos o crate `tokio` internamente em `trpl` porque
ele é bem testado e amplamente utilizado.

Em alguns casos, `trpl` também renomeia ou encapsula as APIs originais para que
você mantenha o foco nos detalhes relevantes para este capítulo. Se quiser
entender o que o crate faz, recomendamos que examine [seu
código-fonte][crate-source]. Você poderá ver de qual crate vem cada
reexportação, e deixamos comentários extensos explicando o que o crate faz.

Crie um novo projeto binário chamado `hello-async` e adicione o crate `trpl`
como dependência:

```console
$ cargo new hello-async
$ cd hello-async
$ cargo add trpl
```

Agora podemos usar os vários componentes fornecidos por `trpl` para escrever
nosso primeiro programa assíncrono. Criaremos uma pequena ferramenta de linha de
comando que busca duas páginas da web, extrai o elemento `<title>` de cada uma e
imprime o título da página que concluir todo esse processo primeiro.

### Definição da função page_title

Vamos começar escrevendo uma função que recebe a URL de uma página como
parâmetro, faz uma requisição a ela e retorna o texto do elemento `<title>`
(veja a Listagem 17-1).

<Listing number="17-1" file-name="src/main.rs" caption="Definição de uma função assíncrona para obter o elemento de título de uma página HTML">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-01/src/main.rs:all}}
```

</Listing>

Primeiro, definimos uma função chamada `page_title` e a marcamos com a
palavra-chave `async`. Depois, usamos a função `trpl::get` para buscar o
conteúdo da URL que for passada e adicionamos a palavra-chave `await` para
aguardar a resposta. Para obter o texto de `response`, chamamos seu método
`text` e mais uma vez aguardamos com a palavra-chave `await`. Essas duas etapas
são assíncronas. No caso da função `get`, precisamos esperar que o servidor
envie de volta a primeira parte da resposta, que incluirá cabeçalhos HTTP,
cookies e assim por diante e que pode ser entregue separadamente do corpo da
resposta. Especialmente se o corpo for muito grande, pode levar algum tempo até
que ele chegue por inteiro. Como precisamos esperar que a resposta chegue _por
inteiro_, o método `text` também é assíncrono.

Precisamos aguardar explicitamente esses dois futures, pois os futures em Rust
são _preguiçosos_, ou seja, não fazem nada até que você peça que o façam com a
palavra-chave `await`. (Na verdade, o Rust exibirá um aviso do compilador se
você não usar um future.) Isso talvez lhe lembre a discussão sobre iteradores na
seção [“Processamento de uma série de itens com
iteradores”][iterators-lazy]<!-- ignore --> do Capítulo 13. Os iteradores não
fazem nada a menos que você chame seu método `next`, seja diretamente ou usando
laços `for` ou métodos como `map` que usam `next` internamente. Da mesma forma,
os futures não fazem nada a menos que você peça explicitamente. Essa avaliação
preguiçosa permite que o Rust evite executar código assíncrono até que ele seja
realmente necessário.

> Note: Isso difere do comportamento que vimos ao usar `thread::spawn` na seção
> [“Criação de uma nova thread com spawn”][thread-spawn]<!-- ignore --> do
> Capítulo 16, em que a closure que passamos a outra thread começou a ser
> executada imediatamente. Também difere da forma como muitas outras
> linguagens abordam a programação assíncrona. Mas é importante para que o
> Rust possa oferecer suas garantias de desempenho, assim como ocorre com
> os iteradores.

Uma vez de posse de `response_text`, podemos analisá-lo e convertê-lo em uma
instância do tipo `Html` usando `Html::parse`. Em vez de uma string bruta, agora
temos um tipo de dados que podemos usar para trabalhar com o HTML como uma
estrutura de dados mais rica. Em particular, podemos usar o método
`select_first` para encontrar a primeira ocorrência de um determinado seletor
CSS. Ao passar a string `"title"`, obteremos o primeiro elemento `<title>` do
documento, se houver um. Como pode não haver nenhum elemento correspondente,
`select_first` retorna um `Option<ElementRef>`. Por fim, usamos o método
`Option::map`, que nos permite trabalhar com o item do `Option` se ele estiver
presente e não fazer nada caso contrário. (Também poderíamos usar uma expressão
`match` aqui, mas `map` é mais idiomático.) No corpo da função que fornecemos a
`map`, chamamos `inner_html` em `title` para obter seu conteúdo, que é uma
`String`. No fim das contas, temos um `Option<String>`.

Observe que a palavra-chave `await` do Rust vem _depois_ da expressão que você
está aguardando, e não antes dela. Ou seja, é uma palavra-chave _pós-fixada_.
Isso pode diferir do que você está acostumado a ver se já usou `async` em outras
linguagens, mas em Rust isso torna muito mais agradável trabalhar com cadeias de
métodos. Assim, poderíamos alterar o corpo de `page_title` para encadear as
chamadas das funções `trpl::get` e `text` com `await` entre elas, como mostra a
Listagem 17-2.

<Listing number="17-2" file-name="src/main.rs" caption="Encadeamento com a palavra-chave `await`">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-02/src/main.rs:chaining}}
```

</Listing>

Com isso, conseguimos escrever nossa primeira função assíncrona! Antes de
adicionar código a `main` para chamá-la, vamos falar um pouco mais sobre o que
escrevemos e o que isso significa.

Quando o Rust encontra um _bloco_ marcado com a palavra-chave `async`, ele o
compila em um tipo de dados anônimo e único que implementa a trait `Future`.
Quando o Rust encontra uma _função_ marcada com `async`, ele a compila em uma
função não assíncrona cujo corpo é um bloco assíncrono. O tipo de retorno de uma
função assíncrona é o tipo de dados anônimo que o compilador cria para esse
bloco assíncrono.

Assim, escrever `async fn` equivale a escrever uma função que retorna um
_future_ do tipo de retorno. Para o compilador, uma definição de função como a
de `async fn page_title` na Listagem 17-1 equivale aproximadamente a uma função
não assíncrona definida assim:

```rust
# extern crate trpl; // required for mdbook test
use std::future::Future;
use trpl::Html;

fn page_title(url: &str) -> impl Future<Output = Option<String>> {
    async move {
        let text = trpl::get(url).await.text().await;
        Html::parse(&text)
            .select_first("title")
            .map(|title| title.inner_html())
    }
}
```

Vamos examinar cada parte da versão transformada:

- Ela usa a sintaxe `impl Trait` que discutimos no Capítulo 10, na seção
  [“Traits como parâmetros”][impl-trait]<!-- ignore -->.
- O valor retornado implementa a trait `Future` com um tipo associado `Output`.
  Observe que o tipo `Output` é `Option<String>`, o mesmo tipo de retorno
  original da versão `async fn` de `page_title`.
- Todo o código chamado no corpo da função original é envolvido em um bloco
  `async move`. Lembre-se de que blocos são expressões. Esse bloco inteiro é a
  expressão retornada pela função.
- Esse bloco assíncrono produz um valor do tipo `Option<String>`, como acabamos
  de descrever. Esse valor corresponde ao tipo `Output` no tipo de retorno. É
  exatamente como nos outros blocos que você já viu.
- O novo corpo da função é um bloco `async move` devido à maneira como usa o
  parâmetro `url`. (Falaremos muito mais sobre `async` em comparação com
  `async move` mais adiante neste capítulo.)

Agora podemos chamar `page_title` em `main`.

<!-- Old headings. Do not remove or links may break. -->

<a id ="determining-a-single-pages-title"></a>

### Execução de uma função assíncrona com um runtime

Para começar, obteremos o título de uma única página, como mostra a Listagem
17-3. Infelizmente, esse código ainda não compila.

<Listing number="17-3" file-name="src/main.rs" caption="Chamada da função `page_title` a partir de `main` com um argumento fornecido pelo usuário">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-03/src/main.rs:main}}
```

</Listing>

Seguimos o mesmo padrão que usamos para obter argumentos da linha de comando na
seção [“Como aceitar argumentos da linha de comando”][cli-args]<!-- ignore -->
do Capítulo 12. Depois, passamos o argumento da URL a `page_title` e aguardamos
o resultado. Como o valor produzido pelo future é um `Option<String>`, usamos
uma expressão `match` para imprimir mensagens diferentes conforme a página
tivesse ou não um `<title>`.

Só podemos usar a palavra-chave `await` em funções ou blocos assíncronos, e o
Rust não nos permite marcar a função especial `main` como `async`.

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-03
cargo build
copy just the compiler error
-->

```text
error[E0752]: `main` function is not allowed to be `async`
 --> src/main.rs:6:1
  |
6 | async fn main() {
  | ^^^^^^^^^^^^^^^ `main` function is not allowed to be `async`
```

O motivo pelo qual não podemos marcar `main` como `async` é que o código
assíncrono precisa de um _runtime_, um crate Rust que gerencia os detalhes da
execução de código assíncrono. A função `main` de um programa pode _inicializar_
um runtime, mas ela _própria_ não é um runtime. (Veremos mais sobre o motivo
disso em breve.) Todo programa Rust que executa código assíncrono tem pelo menos
um ponto em que configura um runtime que executa os futures.

A maioria das linguagens que oferecem suporte à programação assíncrona inclui um
runtime, mas o Rust não. Em vez disso, há muitos runtimes assíncronos diferentes
disponíveis, cada um com escolhas que equilibram vantagens e desvantagens de
forma adequada ao caso de uso a que se destina. Por exemplo, um servidor web de
alta vazão com muitos núcleos de CPU e grande quantidade de RAM tem necessidades
muito diferentes das de um microcontrolador com um único núcleo, pouca RAM e sem
capacidade de alocação no heap. Os crates que fornecem esses runtimes também
costumam oferecer versões assíncronas de funcionalidades comuns como E/S de
arquivos ou de rede.

Aqui e em todo o restante deste capítulo, usaremos a função `block_on` do crate
`trpl`, que recebe um future como argumento e bloqueia a thread atual até que a
execução desse future termine. Internamente, a chamada a `block_on` configura,
usando o crate `tokio`, um runtime que é usado para executar o future passado
(no crate `trpl`, o comportamento de `block_on` é semelhante ao das funções
`block_on` de outros crates de runtime). Quando o future termina, `block_on`
retorna o valor que ele tiver produzido.

Poderíamos passar o future retornado por `page_title` diretamente a `block_on`
e, assim que ele terminasse, fazer a correspondência com o `Option<String>`
resultante, como tentamos fazer na Listagem 17-3. No entanto, na maioria dos
exemplos do capítulo (e na maior parte do código assíncrono do mundo real),
faremos mais do que uma única chamada de função assíncrona, então passaremos um
bloco `async` e aguardaremos explicitamente o resultado da chamada a
`page_title`, como na Listagem 17-4.

<Listing number="17-4" caption="Como aguardar um bloco assíncrono com `trpl::block_on`" file-name="src/main.rs">

<!-- should_panic,noplayground because mdbook test does not pass args -->

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch17-async-await/listing-17-04/src/main.rs:run}}
```

</Listing>

Quando executamos esse código, obtemos o comportamento que esperávamos
inicialmente:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-04
cargo build # skip all the build noise
cargo run -- "https://www.rust-lang.org"
# copy the output here
-->

```console
$ cargo run -- "https://www.rust-lang.org"
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.05s
     Running `target/debug/async_await 'https://www.rust-lang.org'`
The title for https://www.rust-lang.org was
            Rust Programming Language
```

Ufa, finalmente temos código assíncrono funcionando! Mas, antes de adicionar o
código para colocar dois sites em uma corrida, vamos voltar brevemente nossa
atenção para o funcionamento dos futures.

Cada _ponto de espera_, ou seja, cada lugar em que o código usa a palavra-chave
`await`, representa um ponto em que o controle é devolvido ao runtime. Para que
isso funcione, o Rust precisa acompanhar o estado envolvido no bloco assíncrono
para que o runtime possa iniciar outro trabalho e depois voltar quando estiver
pronto para tentar avançar novamente no primeiro. Trata-se de uma máquina de
estados invisível, como se você tivesse escrito um enum como este para salvar o
estado atual em cada ponto de espera:

```rust
{{#rustdoc_include ../listings/ch17-async-await/no-listing-state-machine/src/lib.rs:enum}}
```

Escrever à mão o código para fazer a transição entre os estados, porém, seria
tedioso e propenso a erros, especialmente quando fosse necessário adicionar mais
funcionalidades e estados ao código posteriormente. Felizmente, o compilador do
Rust cria e gerencia automaticamente as estruturas de dados da máquina de
estados para código assíncrono. Todas as regras normais de empréstimo e
ownership relativas a estruturas de dados continuam válidas e, felizmente, o
compilador também se encarrega de verificá-las para nós e fornece mensagens de
erro úteis. Examinaremos algumas delas mais adiante neste capítulo.

Em última análise, algo precisa executar essa máquina de estados, e esse algo é
um runtime. (É por isso que você pode encontrar menções a _executores_ ao
pesquisar runtimes. Um executor é a parte de um runtime responsável por executar
o código assíncrono.)

Agora você pode ver por que o compilador nos impediu de transformar a própria
`main` em uma função assíncrona na Listagem 17-3. Se `main` fosse uma função
assíncrona, outra coisa precisaria gerenciar a máquina de estados de qualquer
future que `main` retornasse, mas `main` é o ponto de partida do programa! Em
vez disso, chamamos a função `trpl::block_on` em `main` para configurar um
runtime e executar o future retornado pelo bloco `async` até sua conclusão.

> Note: Alguns runtimes fornecem macros para que você _possa_ escrever uma
> função `main` assíncrona. Essas macros reescrevem
> `async fn main() { ... }` como uma `fn
> main` normal, que faz a mesma coisa que fizemos à mão na Listagem 17-4,
> ou seja, chama uma função que executa um future até sua conclusão, como
> faz `trpl::block_on`.

Agora vamos juntar essas peças e ver como podemos escrever código concorrente.

<!-- Old headings. Do not remove or links may break. -->

<a id="racing-our-two-urls-against-each-other"></a>

### Disputa simultânea entre duas URLs

Na Listagem 17-5, chamamos `page_title` com duas URLs diferentes passadas pela
linha de comando e as colocamos em uma corrida, selecionando o future que
terminar primeiro.

<Listing number="17-5" caption="Chamada de `page_title` para duas URLs para ver qual retorna primeiro" file-name="src/main.rs">

<!-- should_panic,noplayground because mdbook does not pass args -->

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch17-async-await/listing-17-05/src/main.rs:all}}
```

</Listing>

Começamos chamando `page_title` para cada uma das URLs fornecidas pelo usuário.
Salvamos os futures resultantes como `title_fut_1` e `title_fut_2`. Lembre-se de
que eles ainda não fazem nada, pois os futures são preguiçosos e ainda não os
aguardamos. Depois, passamos os futures a `trpl::select`, que retorna um valor
para indicar qual dos futures passados a ela termina primeiro.

> Note: Internamente, `trpl::select` se baseia em uma função `select` mais geral
> definida no crate `futures`. No crate `futures`, a função `select` pode
> fazer muitas coisas que a função `trpl::select` não pode, mas também tem
> uma complexidade adicional que podemos deixar de lado por enquanto.

Qualquer um dos futures pode legitimamente “vencer”, portanto não faz sentido
retornar um `Result`. Em vez disso, `trpl::select` retorna um tipo que ainda não
vimos, `trpl::Either`. O tipo `Either` é um tanto semelhante a um `Result` por
ter dois casos. Ao contrário de `Result`, porém, não há noção de sucesso ou
fracasso incorporada a `Either`. Em vez disso, ele usa `Left` e `Right` para
indicar “um ou outro”:

```rust
enum Either<A, B> {
    Left(A),
    Right(B),
}
```

A função `select` retorna `Left` com a saída do respectivo future se o primeiro
argumento vencer e `Right` com a saída do segundo future passado como argumento
se _esse_ vencer. Isso corresponde à ordem em que os argumentos aparecem na
chamada da função, em que o primeiro argumento fica à esquerda do segundo.

Também atualizamos `page_title` para retornar a mesma URL que foi passada.
Assim, se a página que retornar primeiro não tiver um `<title>` que possamos
determinar, ainda poderemos imprimir uma mensagem significativa. Com essas
informações disponíveis, concluímos atualizando a saída de `println!` para
indicar tanto qual URL terminou primeiro quanto qual é o `<title>` da página da
web nessa URL, se houver.

Agora você criou um pequeno extrator de dados da web que funciona! Escolha duas
URLs e execute a ferramenta de linha de comando. Talvez você descubra que alguns
sites são sistematicamente mais rápidos que outros, enquanto em outros casos o
site mais rápido varia de uma execução para outra. O mais importante é que você
aprendeu os fundamentos do trabalho com futures, por isso agora podemos nos
aprofundar no que podemos fazer com a programação assíncrona.

[impl-trait]: ch10-02-traits.html#traits-as-parameters
[iterators-lazy]: ch13-02-iterators.html
[thread-spawn]: ch16-01-threads.html#creating-a-new-thread-with-spawn
[cli-args]: ch12-01-accepting-command-line-arguments.html

<!-- TODO: map source link version to version of Rust? -->

[crate-source]: https://github.com/rust-lang/book/tree/main/packages/trpl
[futures-crate]: https://crates.io/crates/futures
[tokio]: https://tokio.rs
