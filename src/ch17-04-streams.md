<!-- Old headings. Do not remove or links may break. -->

<a id="streams"></a>

## Streams: futures em sequência

Lembre-se de como usamos o receptor de nosso canal assíncrono anteriormente
neste capítulo, na seção [“Passagem de
mensagens”][17-02-messages]<!-- ignore -->. O método assíncrono `recv` produz
uma sequência de itens ao longo do tempo. Esse é um exemplo de um padrão muito
mais geral conhecido como _stream_. Muitos conceitos são naturalmente
representados como streams, como itens que se tornam disponíveis em uma fila,
blocos de dados extraídos incrementalmente do sistema de arquivos quando o
conjunto completo de dados é grande demais para a memória do computador ou dados
que chegam pela rede ao longo do tempo. Como streams são futures, podemos
usá-los com qualquer outro tipo de future e combiná-los de maneiras
interessantes. Por exemplo, podemos agrupar eventos em lotes para evitar
disparar um número excessivo de chamadas de rede, definir tempos limite para
sequências de operações demoradas ou limitar a frequência de eventos da
interface do usuário para evitar trabalho desnecessário.

Vimos uma sequência de itens no Capítulo 13, quando examinamos a trait Iterator
na seção [“A trait Iterator e o método `next`”][iterator-trait]<!--
ignore -->, mas há duas diferenças entre os iteradores e o receptor do canal
assíncrono. A primeira diferença é o tempo. Os iteradores são síncronos,
enquanto o receptor do canal é assíncrono. A segunda diferença é a API. Ao
trabalhar diretamente com `Iterator`, chamamos seu método síncrono `next`. No
caso específico do stream `trpl::Receiver`, chamamos em vez disso um método
assíncrono `recv`. No restante, essas APIs parecem muito semelhantes, e essa
semelhança não é coincidência. Um stream é como uma forma assíncrona de
iteração. No entanto, enquanto o `trpl::Receiver` espera especificamente pelo
recebimento de mensagens, a API de streams de uso geral é muito mais abrangente.
Ela fornece o próximo item como faz `Iterator`, mas de forma assíncrona.

A semelhança entre iteradores e streams em Rust significa que de fato podemos
criar um stream a partir de qualquer iterador. Assim como com um iterador,
podemos trabalhar com um stream chamando seu método `next` e depois aguardando a
saída, como na Listagem 17-21, que ainda não compila.

<Listing number="17-21" caption="Criação de um stream a partir de um iterador e impressão de seus valores" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-21/src/main.rs:stream}}
```

</Listing>

Começamos com um array de números, que convertemos em um iterador no qual
chamamos `map` para dobrar todos os valores. Depois, convertemos o iterador em
um stream usando a função `trpl::stream_from_iter`. Em seguida, percorremos os
itens do stream à medida que chegam com o laço `while let`.

Infelizmente, quando tentamos executar o código, ele não compila e recebemos a
informação de que não há um método `next` disponível:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-21
cargo build
copy only the error output
-->

```text
error[E0599]: no method named `next` found for struct `tokio_stream::iter::Iter` in the current scope
  --> src/main.rs:10:40
   |
10 |         while let Some(value) = stream.next().await {
   |                                        ^^^^
   |
   = help: items from traits can only be used if the trait is in scope
help: the following traits which provide `next` are implemented but not in scope; perhaps you want to import one of them
   |
1  + use crate::trpl::StreamExt;
   |
1  + use futures_util::stream::stream::StreamExt;
   |
1  + use std::iter::Iterator;
   |
1  + use std::str::pattern::Searcher;
   |
help: there is a method `try_next` with a similar name
   |
10 |         while let Some(value) = stream.try_next().await {
   |                                        ~~~~~~~~
```

Como essa saída explica, o motivo do erro do compilador é que precisamos ter a
trait certa no escopo para poder usar o método `next`. Considerando nossa
discussão até aqui, seria razoável esperar que essa trait fosse `Stream`, mas na
verdade é `StreamExt`. Abreviação de _extension_ (extensão), `Ext` é um padrão
comum na comunidade Rust para estender uma trait com outra.

A trait `Stream` define uma interface de baixo nível que, na prática, combina as
traits `Iterator` e `Future`. A trait `StreamExt` fornece um conjunto de APIs de
nível mais alto sobre `Stream`, incluindo o método `next` e outros métodos
utilitários semelhantes aos fornecidos pela trait `Iterator`. As traits `Stream`
e `StreamExt` ainda não fazem parte da biblioteca padrão do Rust, mas a maioria
dos crates do ecossistema usa definições semelhantes.

A solução para o erro do compilador é adicionar uma instrução `use` para
`trpl::StreamExt`, como na Listagem 17-22.

<Listing number="17-22" caption="Uso bem-sucedido de um iterador como base para um stream" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-22/src/main.rs:all}}
```

</Listing>

Com todas essas peças reunidas, esse código funciona como queremos! Além disso,
agora que temos `StreamExt` no escopo, podemos usar todos os seus métodos
utilitários, assim como com os iteradores.

[17-02-messages]: ch17-02-concurrency-with-async.html#message-passing
[iterator-trait]: ch13-02-iterators.html#the-iterator-trait-and-the-next-method
