## Controlling How Tests Are Run

Assim como `cargo run` compila seu código e depois executa o binário resultante,
`cargo test` compila seu código em modo de teste e executa o binário de testes
resultante. O comportamento padrão do binário produzido por `cargo test` é
executar todos os testes em paralelo e capturar a saída gerada durante a
execução dos testes, impedindo que essa saída seja exibida e facilitando a
leitura da saída relacionada aos resultados dos testes. Você pode, no entanto,
especificar opções de linha de comando para alterar esse comportamento padrão.

Algumas opções de linha de comando são destinadas a `cargo test` e outras, ao
binário de testes resultante. Para separar esses dois tipos de argumentos, liste
os argumentos destinados a `cargo test`, seguidos do separador `--` e depois dos
argumentos destinados ao binário de testes. Executar `cargo test --help` exibe
as opções que você pode usar com `cargo test`, e executar `cargo test -- --help`
exibe as opções que você pode usar depois do separador. Essas opções também
estão documentadas na [seção “Tests” de _The `rustc` Book_][tests].

[tests]: https://doc.rust-lang.org/rustc/tests/index.html

### Execução de testes em paralelo ou em sequência

Quando você executa vários testes, por padrão eles são executados em paralelo
usando threads, o que significa que terminam mais depressa e você recebe um
retorno mais cedo. Como os testes são executados ao mesmo tempo, você precisa
garantir que não dependam uns dos outros nem de nenhum estado compartilhado,
inclusive de um ambiente compartilhado, como o diretório de trabalho atual ou as
variáveis de ambiente.

Por exemplo, digamos que cada um dos seus testes execute um código que cria um
arquivo em disco chamado _test-output.txt_ e grava alguns dados nesse arquivo.
Em seguida, cada teste lê os dados do arquivo e afirma que ele contém
determinado valor, diferente em cada teste. Como os testes são executados ao
mesmo tempo, um deles pode sobrescrever o arquivo no intervalo entre a escrita e
a leitura do arquivo por outro teste. Esse segundo teste então falhará porque os
testes interferiram um no outro durante a execução em paralelo, e não porque o
código esteja incorreto. Uma solução é garantir que cada teste grave em um
arquivo diferente. Outra é executar um teste de cada vez.

Se você não quiser executar os testes em paralelo ou quiser um controle mais
preciso sobre o número de threads usadas, pode passar ao binário de testes a
opção `--test-threads` e o número de threads que deseja usar. Veja o exemplo a
seguir:

```console
$ cargo test -- --test-threads=1
```

Definimos o número de threads de teste como `1`, instruindo o programa a não
usar nenhum paralelismo. Executar os testes com uma única thread levará mais
tempo do que executá-los em paralelo, mas os testes não interferirão uns nos
outros se compartilharem estado.

### Exibição da saída de funções

Por padrão, se um teste passar, a biblioteca de testes do Rust captura tudo o
que for impresso na saída padrão. Por exemplo, se chamarmos `println!` em um
teste e o teste passar, não veremos a saída de `println!` no terminal. Veremos
apenas a linha que indica que o teste passou. Se um teste falhar, veremos tudo o
que foi impresso na saída padrão junto com o restante da mensagem de falha.

Como exemplo, a Listagem 11-10 contém uma função trivial que imprime o valor de
seu parâmetro e retorna 10, além de um teste que passa e um teste que falha.

<Listing number="11-10" file-name="src/lib.rs" caption="Testes para uma função que chama `println!`">

```rust,panics,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-10/src/lib.rs}}
```

</Listing>

Quando executarmos esses testes com `cargo test`, veremos a seguinte saída:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-10/output.txt}}
```

Observe que em nenhum lugar dessa saída vemos `I got the value 4`, que é
impresso durante a execução do teste que passa. Essa saída foi capturada. A
saída do teste que falhou, `I got the value 8`, aparece na seção de resumo dos
testes, que também mostra a causa da falha do teste.

Se quisermos ver os valores impressos também nos testes que passam, podemos
instruir o Rust a mostrar também a saída dos testes bem-sucedidos com
`--show-output`:

```console
$ cargo test -- --show-output
```

Quando executamos novamente os testes da Listagem 11-10 com a opção
`--show-output`, vemos a seguinte saída:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-01-show-output/output.txt}}
```

### Running a Subset of Tests by Name

Às vezes, executar uma suíte de testes completa pode levar muito tempo. Se
estiver trabalhando no código de uma área específica, talvez você queira
executar apenas os testes relacionados a esse código. Você pode escolher quais
testes executar passando a `cargo test` como argumento o nome ou os nomes dos
testes que deseja executar.

Para demonstrar como executar um subconjunto de testes, primeiro criaremos três
testes para nossa função `add_two`, como mostra a Listagem 11-11, e escolheremos
quais executar.

<Listing number="11-11" file-name="src/lib.rs" caption="Três testes com três nomes diferentes">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-11/src/lib.rs}}
```

</Listing>

Se executarmos os testes sem passar nenhum argumento, como vimos anteriormente,
todos serão executados em paralelo:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-11/output.txt}}
```

#### Execução de testes individuais

Podemos passar o nome de qualquer função de teste a `cargo test` para executar
apenas esse teste:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-02-single-test/output.txt}}
```

Apenas o teste com o nome `one_hundred` foi executado. Os outros dois testes não
correspondiam a esse nome. A saída dos testes nos informa que havia outros
testes que não foram executados ao exibir `2 filtered out` no fim.

Não podemos especificar os nomes de vários testes dessa maneira. Apenas o
primeiro valor fornecido a `cargo test` será usado. Mas há uma maneira de
executar vários testes.

#### Filtragem para executar vários testes

Podemos especificar parte de um nome de teste, e qualquer teste cujo nome
corresponda a esse valor será executado. Por exemplo, como os nomes de dois dos
nossos testes contêm `add`, podemos executar esses dois com `cargo test add`:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-03-multiple-tests/output.txt}}
```

Esse comando executou todos os testes com `add` no nome e excluiu da execução o
teste chamado `one_hundred`. Observe também que o módulo em que um teste aparece
passa a fazer parte do nome do teste, de modo que podemos executar todos os
testes de um módulo filtrando pelo nome do módulo.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-some-tests-unless-specifically-requested"></a>

### Ignoring Tests Unless Specifically Requested

Às vezes, alguns testes específicos podem levar muito tempo para serem
executados, por isso talvez você queira excluí-los da maioria das execuções de
`cargo test`. Em vez de listar como argumentos todos os testes que deseja
executar, você pode anotar os testes demorados com o atributo `ignore` para
excluí-los, como mostramos aqui:

<span class="filename">Nome do arquivo: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-11-ignore-a-test/src/lib.rs:here}}
```

Depois de `#[test]`, adicionamos a linha `#[ignore]` ao teste que queremos
excluir. Agora, quando executamos nossos testes, `it_works` é executado, mas
`expensive_test` não:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-11-ignore-a-test/output.txt}}
```

A função `expensive_test` aparece na lista como `ignored`. Se quisermos executar
apenas os testes ignorados, podemos usar `cargo test -- --ignored`:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-04-running-ignored/output.txt}}
```

Ao controlar quais testes são executados, você pode garantir que os resultados
de `cargo test` sejam retornados rapidamente. Quando chegar a um ponto em que
faça sentido verificar os resultados dos testes marcados como `ignored` e tiver
tempo para esperar pelos resultados, você poderá executar
`cargo test -- --ignored` em vez disso. Se quiser executar todos os testes,
sejam eles ignorados ou não, pode executar `cargo test -- --include-ignored`.
