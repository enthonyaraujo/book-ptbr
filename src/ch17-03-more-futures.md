
<!-- Old headings. Do not remove or links may break. -->

<a id="yielding"></a>

### Como devolver o controle ao runtime

Lembre-se de que, como vimos na seção [“Nosso primeiro programa
assíncrono”][async-program]<!-- ignore -->, em cada ponto de espera o Rust dá ao
runtime a oportunidade de pausar a tarefa e passar para outra se o future
aguardado não estiver pronto. A recíproca também é verdadeira. O Rust _só_ pausa
blocos assíncronos e devolve o controle a um runtime em um ponto de espera. Tudo
entre os pontos de espera é síncrono.

Isso significa que, se você realizar muito trabalho em um bloco assíncrono sem
um ponto de espera, esse future impedirá que os demais avancem. Às vezes, você
pode ouvir dizer que um future está _causando inanição_ nos outros futures. Em
alguns casos, isso pode não ser um grande problema. No entanto, se estiver
fazendo algum tipo de preparação custosa ou trabalho demorado, ou se tiver um
future que continuará realizando uma determinada tarefa indefinidamente, você
precisará pensar em quando e onde devolver o controle ao runtime.

Vamos simular uma operação demorada para ilustrar o problema da inanição e
depois explorar como resolvê-lo. A Listagem 17-14 apresenta uma função `slow`.

<Listing number="17-14" caption="Uso de `thread::sleep` para simular operações lentas" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-14/src/main.rs:slow}}
```

</Listing>

Esse código usa `std::thread::sleep` em vez de `trpl::sleep` para que a chamada
a `slow` bloqueie a thread atual por um determinado número de milissegundos.
Podemos usar `slow` para representar operações do mundo real que são ao mesmo
tempo demoradas e bloqueantes.

Na Listagem 17-15, usamos `slow` para emular a realização desse tipo de trabalho
limitado pela CPU em um par de futures.

<Listing number="17-15" caption="Chamada da função `slow` para simular operações lentas" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-15/src/main.rs:slow-futures}}
```

</Listing>

Cada future só devolve o controle ao runtime _depois_ de realizar uma série de
operações lentas. Se executar esse código, você verá esta saída:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-15/
cargo run
copy just the output
-->

```text
'a' started.
'a' ran for 30ms
'a' ran for 10ms
'a' ran for 20ms
'b' started.
'b' ran for 75ms
'b' ran for 10ms
'b' ran for 15ms
'b' ran for 350ms
'a' finished.
```

Assim como na Listagem 17-5, em que usamos `trpl::select` para colocar em uma
corrida os futures que buscavam o conteúdo de duas URLs, `select` ainda termina
assim que `a` termina. No entanto, as chamadas a `slow` nos dois futures não se
intercalam. O future `a` realiza todo o seu trabalho até que se aguarde a
chamada a `trpl::sleep`, depois o future `b` realiza todo o seu trabalho até que
se aguarde sua própria chamada a `trpl::sleep` e, por fim, o future `a` termina.
Para permitir que ambos os futures avancem entre suas tarefas lentas, precisamos
de pontos de espera para podermos devolver o controle ao runtime. Isso significa
que precisamos de algo que possamos aguardar!

Já podemos ver esse tipo de transferência de controle na Listagem 17-15. Se
removêssemos o `trpl::sleep` no fim do future `a`, ele terminaria sem que o
future `b` fosse executado _uma vez sequer_. Vamos experimentar usar a função
`trpl::sleep` como ponto de partida para permitir que as operações se alternem
ao avançar, como mostra a Listagem 17-16.

<Listing number="17-16" caption="Uso de `trpl::sleep` para permitir que as operações se alternem ao avançar" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-16/src/main.rs:here}}
```

</Listing>

Adicionamos chamadas a `trpl::sleep` com pontos de espera entre as chamadas a
`slow`. Agora o trabalho dos dois futures se intercala:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-16
cargo run
copy just the output
-->

```text
'a' started.
'a' ran for 30ms
'b' started.
'b' ran for 75ms
'a' ran for 10ms
'b' ran for 10ms
'a' ran for 20ms
'b' ran for 15ms
'a' finished.
```

O future `a` ainda é executado por algum tempo antes de passar o controle a `b`,
pois chama `slow` antes mesmo de chamar `trpl::sleep`, mas depois disso os
futures se alternam toda vez que um deles atinge um ponto de espera. Neste caso,
fizemos isso após cada chamada a `slow`, mas poderíamos dividir o trabalho da
maneira que nos parecesse mais adequada.

No entanto, aqui não queremos de fato _dormir_, pois queremos avançar o mais
rápido possível. Só precisamos devolver o controle ao runtime. Podemos fazer
isso diretamente, usando a função `trpl::yield_now`. Na Listagem 17-17,
substituímos todas aquelas chamadas a `trpl::sleep` por `trpl::yield_now`.

<Listing number="17-17" caption="Uso de `yield_now` para permitir que as operações se alternem ao avançar" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-17/src/main.rs:yields}}
```

</Listing>

Esse código deixa mais clara a intenção real e pode ser significativamente mais
rápido do que usar `sleep`, pois temporizadores como o usado por `sleep` muitas
vezes têm limites de granularidade. A versão de `sleep` que estamos usando, por
exemplo, sempre fará uma pausa de pelo menos um milissegundo, mesmo que passemos
a ela uma `Duration` de um nanossegundo. Mais uma vez, os computadores modernos
são _rápidos_, são capazes de fazer muita coisa em um milissegundo!

Isso significa que a programação assíncrona pode ser útil até para tarefas
limitadas pela capacidade de computação, dependendo do que mais seu programa
estiver fazendo, pois oferece uma ferramenta útil para estruturar as relações
entre diferentes partes do programa (mas com o custo adicional da máquina de
estados assíncrona). Essa é uma forma de _multitarefa cooperativa_, em que cada
future tem o poder de determinar quando passa o controle adiante por meio de
pontos de espera. Portanto, cada future também tem a responsabilidade de evitar
bloquear por tempo demais. Em alguns sistemas operacionais embarcados baseados
em Rust, essa é a _única_ forma de multitarefa!

É claro que, em código do mundo real, em geral você não alternará chamadas de
função com pontos de espera em cada linha. Embora ceder o controle dessa forma
tenha um custo relativamente baixo, esse custo não é zero. Em muitos casos,
tentar subdividir uma tarefa limitada pela capacidade de computação pode
torná-la significativamente mais lenta, de modo que às vezes é melhor para o
desempenho _geral_ deixar uma operação bloquear por um breve período. Sempre
faça medições para descobrir quais são os verdadeiros gargalos de desempenho do
seu código. No entanto, é importante ter em mente a dinâmica subjacente se você
_estiver_ vendo muito trabalho ocorrer em série quando esperava que ocorresse de
forma concorrente!

### Building Our Own Async Abstractions

Também podemos compor futures para criar novos padrões. Por exemplo, podemos
construir uma função `timeout` com os componentes assíncronos que já temos.
Quando terminarmos, o resultado será outro componente que poderemos usar para
criar ainda mais abstrações assíncronas.

A Listagem 17-18 mostra como esperaríamos que essa função `timeout` funcionasse
com um future lento.

<Listing number="17-18" caption="Uso da função `timeout` que imaginamos para executar uma operação lenta com um limite de tempo" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-18/src/main.rs:here}}
```

</Listing>

Vamos implementar isso! Para começar, vamos pensar na API de `timeout`:

- Ela própria precisa ser uma função assíncrona para que possamos aguardá-la.
- Seu primeiro parâmetro deve ser um future a executar. Podemos torná-lo
  genérico para que funcione com qualquer future.
- Seu segundo parâmetro será o tempo máximo de espera. Se usarmos uma
  `Duration`, será fácil repassá-la a `trpl::sleep`.
- Ela deve retornar um `Result`. Se o future terminar com sucesso, o `Result`
  será `Ok` com o valor produzido pelo future. Se o tempo limite se esgotar
  primeiro, o `Result` será `Err` com a duração da espera pelo tempo limite.

A Listagem 17-19 mostra essa declaração.

<!-- This is not tested because it intentionally does not compile. -->

<Listing number="17-19" caption="Definição da assinatura de `timeout`" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-19/src/main.rs:declaration}}
```

</Listing>

Isso atende a nossos objetivos quanto aos tipos. Agora vamos pensar no
_comportamento_ de que precisamos. Queremos colocar o future passado em uma
corrida contra a duração. Podemos usar `trpl::sleep` para criar um future
temporizador a partir da duração e usar `trpl::select` para executar esse
temporizador juntamente com o future passado por quem chama a função.

Na Listagem 17-20, implementamos `timeout` fazendo a correspondência com o
resultado de aguardar `trpl::select`.

<Listing number="17-20" caption="Definição de `timeout` com `select` e `sleep`" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-20/src/main.rs:implementation}}
```

</Listing>

A implementação de `trpl::select` não é justa, pois sempre consulta os
argumentos na ordem em que são passados (outras implementações de `select`
escolhem aleatoriamente qual argumento consultar primeiro). Assim, passamos
`future_to_try` a `select` primeiro para que tenha a oportunidade de terminar
mesmo que `max_time` seja uma duração muito curta. Se `future_to_try` terminar
primeiro, `select` retornará `Left` com a saída de `future_to_try`. Se `timer`
terminar primeiro, `select` retornará `Right` com a saída do temporizador, `()`.

Se `future_to_try` tiver sucesso e obtivermos um `Left(output)`, retornaremos
`Ok(output)`. Se, por outro lado, o tempo do temporizador de pausa se esgotar e
obtivermos um `Right(())`, ignoraremos o `()` com `_` e retornaremos
`Err(max_time)`.

Com isso, temos uma função `timeout` funcional construída a partir de duas
outras funções auxiliares assíncronas. Se executarmos nosso código, ele
imprimirá o modo de falha após o tempo limite:

```text
Failed after 2 seconds
```

Como os futures podem ser compostos com outros futures, você pode construir
ferramentas realmente poderosas usando componentes assíncronos menores. Por
exemplo, pode usar essa mesma abordagem para combinar tempos limite com novas
tentativas e, por sua vez, usá-los com operações como chamadas de rede (como as
da Listagem 17-5).

Na prática, em geral você trabalhará diretamente com `async` e `await` e, em
segundo plano, com funções como `select` e macros como a macro `join!` para
controlar como os futures mais externos são executados.

Agora já vimos várias maneiras de trabalhar com múltiplos futures ao mesmo
tempo. A seguir, veremos como podemos trabalhar com múltiplos futures em
sequência ao longo do tempo com _streams_.

[async-program]: ch17-01-futures-and-syntax.html#our-first-async-program
