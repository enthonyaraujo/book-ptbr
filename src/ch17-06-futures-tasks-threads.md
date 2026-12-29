## Reunindo tudo: futures, tarefas e threads

Como vimos no [Capítulo 16][ch16]<!-- ignore -->, as threads oferecem uma
abordagem para a concorrência. Vimos outra abordagem neste capítulo, o uso de
programação assíncrona com futures e streams. Se você está se perguntando quando
escolher um método em vez do outro, a resposta é que depende! E, em muitos
casos, a escolha não é entre threads _ou_ programação assíncrona, e sim threads
_e_ programação assíncrona.

Muitos sistemas operacionais já oferecem modelos de concorrência baseados em
threads há décadas e, em consequência, muitas linguagens de programação dão
suporte a eles. No entanto, esses modelos têm suas vantagens e desvantagens. Em
muitos sistemas operacionais, eles usam uma quantidade considerável de memória
para cada thread. As threads também só são uma opção quando o sistema
operacional e o hardware dão suporte a elas. Ao contrário dos computadores de
mesa e dispositivos móveis comuns, alguns sistemas embarcados nem sequer têm um
sistema operacional, portanto também não têm threads.

O modelo assíncrono oferece um conjunto diferente de vantagens e desvantagens
que, em última análise, complementa o anterior. No modelo assíncrono, as
operações concorrentes não exigem threads próprias. Em vez disso, podem ser
executadas em tarefas, como quando usamos `trpl::spawn_task` para iniciar um
trabalho a partir de uma função síncrona na seção sobre streams. Uma tarefa é
semelhante a uma thread, mas, em vez de ser gerenciada pelo sistema operacional,
é gerenciada por código no nível da biblioteca, o runtime.

Há um motivo para as APIs de criação de threads e de tarefas serem tão
semelhantes. As threads delimitam conjuntos de operações síncronas, permitindo a
concorrência _entre_ threads. As tarefas delimitam conjuntos de operações
_assíncronas_, permitindo a concorrência tanto _entre_ tarefas quanto _dentro_
delas, pois uma tarefa pode alternar entre os futures em seu corpo. Por fim, os
futures são a menor unidade de concorrência do Rust, e cada future pode
representar uma árvore de outros futures. O runtime, mais especificamente seu
executor, gerencia tarefas, e as tarefas gerenciam futures. Nesse aspecto, as
tarefas são semelhantes a threads leves gerenciadas pelo runtime, com recursos
adicionais decorrentes de serem gerenciadas por um runtime em vez de pelo
sistema operacional.

Isso não significa que tarefas assíncronas sejam sempre melhores do que threads
(ou vice-versa). A concorrência com threads é, em certos aspectos, um modelo de
programação mais simples do que a concorrência com `async`. Isso pode ser uma
vantagem ou uma desvantagem. As threads seguem um pouco a ideia de “disparar e
esquecer”. Elas não têm um equivalente nativo a um future, portanto simplesmente
são executadas até sua conclusão sem serem interrompidas, exceto pelo próprio
sistema operacional.

E acontece que threads e tarefas muitas vezes funcionam muito bem juntas, pois
as tarefas podem (pelo menos em alguns runtimes) ser movidas entre threads. Na
verdade, internamente, o runtime que temos usado, incluindo as funções
`spawn_blocking` e `spawn_task`, usa múltiplas threads por padrão! Muitos
runtimes usam uma abordagem chamada _roubo de trabalho_ para mover tarefas de
forma transparente entre threads, com base em como as threads estão sendo
utilizadas no momento, para melhorar o desempenho geral do sistema. Essa
abordagem de fato exige threads _e_ tarefas e, portanto, futures.

Ao pensar em qual método usar em cada situação, considere estas regras práticas:

- Se o trabalho for _altamente paralelizável_ (ou seja, limitado pela CPU), como
  o processamento de um grande volume de dados em que cada parte pode ser
  processada separadamente, as threads são uma escolha melhor.
- Se o trabalho for _altamente concorrente_ (ou seja, limitado por E/S), como o
  tratamento de mensagens de muitas fontes diferentes que podem chegar em
  intervalos ou taxas diferentes, a programação assíncrona é uma escolha melhor.

E, se precisar tanto de paralelismo quanto de concorrência, você não precisa
escolher entre threads e programação assíncrona. Pode usá-los juntos livremente,
deixando cada um desempenhar o papel para o qual é mais adequado. Por exemplo, a
Listagem 17-25 mostra um exemplo bastante comum desse tipo de combinação em
código Rust do mundo real.

<Listing number="17-25" caption="Envio de mensagens com código bloqueante em uma thread e espera pelas mensagens em um bloco assíncrono" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-25/src/main.rs:all}}
```

</Listing>

Começamos criando um canal assíncrono e depois uma thread que assume o ownership
do lado transmissor do canal usando a palavra-chave `move`. Dentro da thread,
enviamos os números de 1 a 10, fazendo uma pausa de um segundo entre eles. Por
fim, executamos um future criado com um bloco assíncrono passado a
`trpl::block_on`, como fizemos ao longo do capítulo. Nesse future, aguardamos
essas mensagens, como nos outros exemplos de passagem de mensagens que vimos.

Voltando ao cenário com que abrimos o capítulo, imagine executar um conjunto de
tarefas de codificação de vídeo usando uma thread dedicada (pois a codificação
de vídeo é limitada pela capacidade de computação), mas notificar a interface do
usuário de que essas operações terminaram usando um canal assíncrono. Há
inúmeros exemplos desses tipos de combinação em casos de uso do mundo real.

## Resumo

Esta não é a última vez que você verá concorrência neste livro. O projeto do
[Capítulo 21][ch21]<!-- ignore --> aplicará esses conceitos em uma situação mais
realista do que os exemplos mais simples discutidos aqui e comparará mais
diretamente a resolução de problemas com threads e com tarefas e futures.

Seja qual for a abordagem que escolher, o Rust oferece as ferramentas de que
você precisa para escrever código seguro, rápido e concorrente, seja para um
servidor web de alta vazão ou para um sistema operacional embarcado.

A seguir, falaremos sobre maneiras idiomáticas de modelar problemas e estruturar
soluções à medida que seus programas Rust crescem. Além disso, discutiremos como
as expressões idiomáticas do Rust se relacionam com as que você talvez conheça
da programação orientada a objetos.

[ch16]: ch16-00-concurrency.html
[combining-futures]: ch17-03-more-futures.html#building-our-own-async-abstractions
[streams]: ch17-04-streams.html#composing-streams
[ch21]: ch21-00-final-project-a-web-server.html
