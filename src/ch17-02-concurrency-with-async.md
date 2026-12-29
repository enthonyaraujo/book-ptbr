<!-- Old headings. Do not remove or links may break. -->

<a id="concurrency-with-async"></a>

## Aplicação da concorrência com async

Nesta seção, aplicaremos a programação assíncrona a alguns dos mesmos desafios
de concorrência que enfrentamos com threads no Capítulo 16. Como já falamos de
muitas das ideias fundamentais lá, nesta seção nos concentraremos nas diferenças
entre threads e futures.

Em muitos casos, as APIs para trabalhar com concorrência usando programação
assíncrona são muito semelhantes às usadas com threads. Em outros casos, acabam
sendo bem diferentes. Mesmo quando as APIs de threads e de programação
assíncrona _parecem_ semelhantes, muitas vezes se comportam de maneira diferente
e quase sempre têm características de desempenho diferentes.

<!-- Old headings. Do not remove or links may break. -->

<a id="counting"></a>

### Criação de uma tarefa com `spawn_task`

A primeira operação que abordamos na seção [“Criação de uma nova thread com
`spawn`”][thread-spawn]<!-- ignore --> do Capítulo 16 foi a contagem crescente
em duas threads separadas. Vamos fazer o mesmo usando programação assíncrona. O
crate `trpl` fornece uma função `spawn_task` muito parecida com a API
`thread::spawn` e uma função `sleep` que é uma versão assíncrona da API
`thread::sleep`. Podemos usá-las juntas para implementar o exemplo da contagem,
como mostra a Listagem 17-6.

<Listing number="17-6" caption="Criação de uma nova tarefa para imprimir uma coisa enquanto a tarefa principal imprime outra" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-06/src/main.rs:all}}
```

</Listing>

Como ponto de partida, configuramos nossa função `main` com `trpl::block_on`
para que nossa função de nível superior possa ser assíncrona.

> Note: Deste ponto do capítulo em diante, todos os exemplos incluirão
> exatamente o mesmo código envolvendo o exemplo com `trpl::block_on` em
> `main`, por isso muitas vezes o omitiremos, assim como fazemos com
> `main`. Lembre-se de incluí-lo em seu código!

Em seguida, escrevemos dois laços dentro desse bloco, cada um contendo uma
chamada a `trpl::sleep`, que espera meio segundo (500 milissegundos) antes de
enviar a próxima mensagem. Colocamos um laço no corpo de uma chamada a
`trpl::spawn_task` e o outro em um laço `for` de nível superior. Também
adicionamos um `await` depois das chamadas a `sleep`.

Esse código se comporta de forma semelhante à implementação baseada em threads,
inclusive pelo fato de que você pode ver as mensagens aparecerem em uma ordem
diferente em seu próprio terminal ao executá-lo:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the second task!
hi number 1 from the first task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
```

Esta versão para assim que termina o laço `for` no corpo do bloco assíncrono
principal, pois a tarefa criada por `spawn_task` é encerrada quando a função
`main` termina. Se quiser que a execução prossiga até a conclusão da tarefa,
você precisará usar um identificador de junção para esperar que a primeira
tarefa termine. Com threads, usamos o método `join` para “bloquear” até que a
thread terminasse de executar. Na Listagem 17-7, podemos usar `await` para fazer
a mesma coisa, pois o próprio identificador da tarefa é um future. Seu tipo
`Output` é um `Result`, portanto também o desembrulhamos depois de aguardá-lo.

<Listing number="17-7" caption="Uso de `await` com um identificador de junção para executar uma tarefa até sua conclusão" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-07/src/main.rs:handle}}
```

</Listing>

Esta versão atualizada é executada até que _ambos_ os laços terminem:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the second task!
hi number 1 from the first task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
hi number 6 from the first task!
hi number 7 from the first task!
hi number 8 from the first task!
hi number 9 from the first task!
```

Até agora, parece que a programação assíncrona e as threads nos dão resultados
semelhantes, apenas com uma sintaxe diferente, usando `await` em vez de chamar
`join` no identificador de junção e aguardando as chamadas a `sleep`.

A diferença maior é que não precisamos criar outra thread do sistema operacional
para fazer isso. Na verdade, aqui nem precisamos criar uma tarefa. Como os
blocos assíncronos são compilados em futures anônimos, podemos colocar cada laço
em um bloco assíncrono e fazer o runtime executar ambos até sua conclusão usando
a função `trpl::join`.

Na seção [“Como esperar que todas as threads
terminem”][join-handles]<!-- ignore --> do Capítulo 16, mostramos como usar o
método `join` no tipo `JoinHandle` retornado quando você chama
`std::thread::spawn`. A função `trpl::join` é semelhante, mas para futures.
Quando você fornece dois futures a ela, ela produz um único future novo cuja
saída é uma tupla que contém a saída de cada future passado assim que _ambos_
terminam. Assim, na Listagem 17-8, usamos `trpl::join` para esperar que tanto
`fut1` quanto `fut2` terminem. _Não_ aguardamos `fut1` e `fut2`, e sim o novo
future produzido por `trpl::join`. Ignoramos a saída, pois é apenas uma tupla
que contém dois valores unitários.

<Listing number="17-8" caption="Uso de `trpl::join` para aguardar dois futures anônimos" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-08/src/main.rs:join}}
```

</Listing>

Quando executamos isso, vemos os dois futures serem executados até sua
conclusão:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the first task!
hi number 1 from the second task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
hi number 6 from the first task!
hi number 7 from the first task!
hi number 8 from the first task!
hi number 9 from the first task!
```

Agora você verá exatamente a mesma ordem todas as vezes, o que é muito diferente
do que vimos com threads e com `trpl::spawn_task` na Listagem 17-7. Isso ocorre
porque a função `trpl::join` é _justa_, ou seja, verifica cada future com a
mesma frequência, alternando entre eles, e nunca deixa um disparar na frente se
o outro estiver pronto. Com threads, o sistema operacional decide qual thread
verificar e por quanto tempo deixá-la executar. Na programação assíncrona em
Rust, o runtime decide qual tarefa verificar. (Na prática, os detalhes se
complicam porque um runtime assíncrono pode usar threads do sistema operacional
internamente como parte do gerenciamento da concorrência, de modo que garantir a
equidade pode dar mais trabalho ao runtime, mas ainda é possível!) Os runtimes
não são obrigados a garantir a equidade para uma determinada operação e muitas
vezes oferecem APIs diferentes para que você possa escolher se quer ou não
equidade.

Experimente algumas destas variações na forma de aguardar os futures e veja o
que elas fazem:

- Remova o bloco assíncrono que envolve um dos laços ou os blocos que envolvem
  ambos.
- Aguarde cada bloco assíncrono imediatamente após defini-lo.
- Envolva apenas o primeiro laço em um bloco assíncrono e aguarde o future
  resultante depois do corpo do segundo laço.

Como desafio extra, veja se consegue descobrir qual será a saída em cada caso
_antes_ de executar o código!

<!-- Old headings. Do not remove or links may break. -->

<a id="message-passing"></a>
<a id="counting-up-on-two-tasks-using-message-passing"></a>

### Sending Data Between Two Tasks Using Message Passing

O compartilhamento de dados entre futures também será familiar. Usaremos
novamente a passagem de mensagens, mas desta vez com versões assíncronas dos
tipos e funções. Seguiremos um caminho um pouco diferente do que seguimos na
seção [“Transferência de dados entre threads com passagem de
mensagens”][message-passing-threads]<!-- ignore --> do Capítulo 16 para ilustrar
algumas das principais diferenças entre a concorrência baseada em threads e a
baseada em futures. Na Listagem 17-9, começaremos com apenas um bloco
assíncrono, _sem_ criar uma tarefa separada como fizemos ao criar uma thread
separada.

<Listing number="17-9" caption="Criação de um canal assíncrono e atribuição das duas metades a `tx` e `rx`" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-09/src/main.rs:channel}}
```

</Listing>

Aqui, usamos `trpl::channel`, uma versão assíncrona da API de canais com
múltiplos produtores e um único consumidor que usamos com threads no Capítulo 16.
A versão assíncrona da API difere apenas um pouco da versão baseada em threads.
Ela usa um receptor `rx` mutável em vez de imutável, e seu método `recv` produz
um future que precisamos aguardar em vez de produzir o valor diretamente. Agora
podemos enviar mensagens do transmissor para o receptor. Observe que não
precisamos criar uma thread separada nem sequer uma tarefa. Basta aguardar a
chamada a `rx.recv`.

O método síncrono `Receiver::recv` em `std::mpsc::channel` bloqueia até receber
uma mensagem. O método `trpl::Receiver::recv` não bloqueia, pois é assíncrono.
Em vez de bloquear, ele devolve o controle ao runtime até que uma mensagem seja
recebida ou a extremidade de envio do canal seja fechada. Por outro lado, não
aguardamos a chamada a `send`, pois ela não bloqueia. Ela não precisa bloquear
porque o canal para o qual estamos enviando a mensagem não tem limite de
capacidade.

> Note: Como todo esse código assíncrono é executado em um bloco assíncrono em
> uma chamada a `trpl::block_on`, tudo que está dentro dele pode evitar o
> bloqueio. No entanto, o código _fora_ dele ficará bloqueado à espera do
> retorno da função `block_on`. Essa é justamente a finalidade da função
> `trpl::block_on`. Ela permite que você _escolha_ onde bloquear à espera
> de um conjunto de código assíncrono e, assim, onde fazer a transição
> entre código síncrono e assíncrono.

Observe duas coisas neste exemplo. Primeiro, a mensagem chegará imediatamente.
Segundo, embora usemos um future aqui, ainda não há concorrência. Tudo na
listagem acontece em sequência, como aconteceria se não houvesse futures
envolvidos.

Vamos tratar da primeira parte enviando uma série de mensagens e fazendo uma
pausa entre elas, como mostra a Listagem 17-10.

<!-- We cannot test this one because it never stops! -->

<Listing number="17-10" caption="Envio e recebimento de várias mensagens pelo canal assíncrono e pausa com um `await` entre as mensagens" file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch17-async-await/listing-17-10/src/main.rs:many-messages}}
```

</Listing>

Além de enviar as mensagens, precisamos recebê-las. Neste caso, como sabemos
quantas mensagens vão chegar, poderíamos fazer isso manualmente chamando
`rx.recv().await` quatro vezes. No mundo real, porém, em geral estaremos à
espera de um número _desconhecido_ de mensagens, por isso precisamos continuar
esperando até determinarmos que não há mais mensagens.

Na Listagem 16-10, usamos um laço `for` para processar todos os itens recebidos
de um canal síncrono. No entanto, o Rust ainda não tem uma forma de usar um laço
`for` com uma série de itens _produzidos de forma assíncrona_, por isso
precisamos usar um laço que ainda não vimos, o laço condicional `while let`.
Essa é a versão em laço da construção `if let` que vimos na seção [“Fluxo de
controle conciso com `if
let` e `let...else`”][if-let]<!-- ignore --> do Capítulo 6. O laço continuará em
execução enquanto o padrão que especifica continuar correspondendo ao valor.

A chamada a `rx.recv` produz um future, que aguardamos. O runtime pausará o
future até que ele esteja pronto. Assim que uma mensagem chegar, o future será
resolvido como `Some(message)`, e isso ocorrerá a cada mensagem que chegar.
Quando o canal se fechar, independentemente de ter chegado _alguma_ mensagem, o
future passará a ser resolvido como `None` para indicar que não há mais valores
e que devemos, portanto, parar de consultá-lo, ou seja, parar de aguardar.

O laço `while let` reúne tudo isso. Se o resultado da chamada a
`rx.recv().await` for `Some(message)`, teremos acesso à mensagem e poderemos
usá-la no corpo do laço, assim como poderíamos fazer com `if let`. Se o
resultado for `None`, o laço termina. Toda vez que o laço completa uma iteração,
ele atinge novamente o ponto de espera, de modo que o runtime o pausa outra vez
até que chegue outra mensagem.

Agora o código consegue enviar e receber todas as mensagens. Infelizmente, ainda
há dois problemas. Primeiro, as mensagens não chegam em intervalos de meio
segundo. Elas chegam todas de uma vez, 2 segundos (2.000 milissegundos) depois
de iniciarmos o programa. Além disso, esse programa também nunca termina! Em vez
disso, fica esperando para sempre por novas mensagens. Você precisará encerrá-lo
usando <kbd>ctrl</kbd>-<kbd>C</kbd>.

#### O código dentro de um bloco assíncrono é executado linearmente

Vamos começar examinando por que as mensagens chegam todas de uma vez após o
tempo total de espera, em vez de chegarem com intervalos entre elas. Dentro de
um determinado bloco assíncrono, a ordem em que as palavras-chave `await`
aparecem no código também é a ordem em que são executadas quando o programa
roda.

Há apenas um bloco assíncrono na Listagem 17-10, portanto tudo nele é executado
linearmente. Ainda não há concorrência. Ocorrem todas as chamadas a `tx.send`,
intercaladas com todas as chamadas a `trpl::sleep` e seus respectivos pontos de
espera. Só então o laço `while let` consegue passar por algum dos pontos de
`await` nas chamadas a `recv`.

Para obter o comportamento que queremos, em que a pausa ocorre entre as
mensagens, precisamos colocar as operações de `tx` e `rx` em seus próprios
blocos assíncronos, como mostra a Listagem 17-11. Assim, o runtime pode executar
cada um deles separadamente usando `trpl::join`, como na Listagem 17-8. Mais uma
vez, aguardamos o resultado da chamada a `trpl::join`, e não os futures
individuais. Se aguardássemos os futures individuais em sequência, acabaríamos
voltando a um fluxo sequencial, exatamente o que estamos tentando _não_ fazer.

<!-- We cannot test this one because it never stops! -->

<Listing number="17-11" caption="Separação de `send` e `recv` em seus próprios blocos `async` e espera pelos futures desses blocos" file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch17-async-await/listing-17-11/src/main.rs:futures}}
```

</Listing>

Com o código atualizado da Listagem 17-11, as mensagens são impressas em
intervalos de 500 milissegundos, em vez de todas de uma vez após 2 segundos.

#### Transferência de ownership para um bloco assíncrono

No entanto, o programa ainda nunca termina, devido à maneira como o laço
`while let` interage com `trpl::join`:

- O future retornado por `trpl::join` só termina quando _ambos_ os futures
  passados a ela terminam.
- O future `tx_fut` termina assim que acaba a pausa após o envio da última
  mensagem em `vals`.
- O future `rx_fut` não termina até que o laço `while let` termine.
- O laço `while let` não termina até que a espera por `rx.recv` produza `None`.
- A espera por `rx.recv` só retornará `None` quando a outra extremidade do canal
  estiver fechada.
- O canal só se fechará se chamarmos `rx.close` ou quando o lado transmissor,
  `tx`, for descartado.
- Não chamamos `rx.close` em lugar algum, e `tx` só será descartado quando
  terminar o bloco assíncrono mais externo passado a `trpl::block_on`.
- O bloco não pode terminar porque está bloqueado à espera da conclusão de
  `trpl::join`, o que nos leva de volta ao início desta lista.

No momento, o bloco assíncrono em que enviamos as mensagens apenas _toma
emprestado_ `tx`, pois enviar uma mensagem não exige ownership, mas, se
pudéssemos _mover_ `tx` para dentro desse bloco assíncrono, ele seria descartado
assim que o bloco terminasse. Na seção [“Captura de referências ou transferência
de ownership”][capture-or-move]<!-- ignore --> do Capítulo 13, você aprendeu a
usar a palavra-chave `move` com closures e, como discutimos na seção [“Uso de
closures `move` com threads”][move-threads]<!-- ignore --> do Capítulo 16,
muitas vezes precisamos mover dados para dentro de closures ao trabalhar com
threads. A mesma dinâmica básica se aplica aos blocos assíncronos, portanto a
palavra-chave `move` funciona com blocos assíncronos da mesma forma que com
closures.

Na Listagem 17-12, alteramos o bloco usado para enviar mensagens de `async` para
`async move`.

<Listing number="17-12" caption="Uma revisão do código da Listagem 17-11 que encerra a execução corretamente ao terminar" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-12/src/main.rs:with-move}}
```

</Listing>

Quando executamos _esta_ versão do código, ela se encerra normalmente depois que
a última mensagem é enviada e recebida. A seguir, vamos ver o que precisaria
mudar para enviar dados a partir de mais de um future.

#### Combinação de vários futures com a macro `join!`

Esse canal assíncrono também é um canal com múltiplos produtores, portanto
podemos chamar `clone` em `tx` se quisermos enviar mensagens a partir de vários
futures, como mostra a Listagem 17-13.

<Listing number="17-13" caption="Uso de múltiplos produtores com blocos assíncronos" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-13/src/main.rs:here}}
```

</Listing>

Primeiro, clonamos `tx`, criando `tx1` fora do primeiro bloco assíncrono.
Movemos `tx1` para dentro desse bloco como fizemos antes com `tx`. Depois, mais
adiante, movemos o `tx` original para um _novo_ bloco assíncrono, no qual
enviamos mais mensagens com um intervalo um pouco maior. Por acaso colocamos
esse novo bloco assíncrono depois do bloco assíncrono de recebimento de
mensagens, mas ele poderia muito bem vir antes. O que importa é a ordem em que
os futures são aguardados, e não a ordem em que são criados.

Os dois blocos assíncronos de envio de mensagens precisam ser blocos
`async move` para que tanto `tx` quanto `tx1` sejam descartados quando esses
blocos terminarem. Caso contrário, acabaremos voltando ao mesmo laço infinito em
que começamos.

Por fim, trocamos `trpl::join` por `trpl::join!` para lidar com o future
adicional. A macro `join!` aguarda um número arbitrário de futures quando
sabemos a quantidade de futures em tempo de compilação. Discutiremos como
aguardar uma coleção com um número desconhecido de futures mais adiante neste
capítulo.

Agora vemos todas as mensagens dos dois futures de envio e, como esses futures
usam pausas ligeiramente diferentes após o envio, as mensagens também são
recebidas nesses intervalos diferentes:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
received 'hi'
received 'more'
received 'from'
received 'the'
received 'messages'
received 'future'
received 'for'
received 'you'
```

Exploramos como usar a passagem de mensagens para enviar dados entre futures,
como o código dentro de um bloco assíncrono é executado em sequência, como
transferir o ownership para um bloco assíncrono e como juntar vários futures. A
seguir, vamos discutir como e por que dizer ao runtime que ele pode passar para
outra tarefa.

[thread-spawn]: ch16-01-threads.html#creating-a-new-thread-with-spawn
[join-handles]: ch16-01-threads.html#waiting-for-all-threads-to-finish
[message-passing-threads]: ch16-02-message-passing.html
[if-let]: ch06-03-if-let.html
[capture-or-move]: ch13-01-closures.html#capturing-references-or-moving-ownership
[move-threads]: ch16-01-threads.html#using-move-closures-with-threads
