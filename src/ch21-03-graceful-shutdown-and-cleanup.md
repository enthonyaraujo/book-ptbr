## Encerramento ordenado e liberação de recursos

O código da Listagem 21-20 está respondendo às requisições de forma assíncrona
por meio de um pool de threads, como pretendíamos. Recebemos alguns avisos sobre
os campos `workers`, `id` e `thread`, que não estamos usando diretamente, o que
nos lembra que não estamos fazendo nenhuma limpeza. Quando usamos o método menos
elegante de pressionar <kbd>ctrl</kbd>-<kbd>C</kbd> para interromper a thread
principal, todas as outras threads também são interrompidas imediatamente, mesmo
que estejam no meio do atendimento de uma requisição.

A seguir, então, implementaremos a trait `Drop` para chamar `join` em cada uma
das threads do pool de modo que elas possam concluir as requisições em que estão
trabalhando antes de encerrar. Depois, implementaremos uma maneira de dizer às
threads que devem parar de aceitar novas requisições e encerrar sua execução.
Para ver esse código em ação, modificaremos nosso servidor para aceitar apenas
duas requisições antes de encerrar seu pool de threads de forma ordenada.

Um detalhe a observar à medida que avançamos é que nada disso afeta as partes do
código que tratam da execução das closures, portanto tudo aqui seria igual se
estivéssemos usando um pool de threads para um runtime assíncrono.

### Implementação da trait `Drop` em `ThreadPool`

Vamos começar implementando `Drop` em nosso pool de threads. Quando o pool for
descartado, devemos fazer a junção de todas as nossas threads para garantir que
terminem seu trabalho. A Listagem 21-22 mostra uma primeira tentativa de
implementação de `Drop`. Esse código ainda não funcionará como esperado.

<Listing number="21-22" file-name="src/lib.rs" caption="Junção de cada thread quando o pool de threads sai de escopo">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-22/src/lib.rs:here}}
```

</Listing>

Primeiro, percorremos cada um dos elementos de `workers` do pool de threads.
Usamos `&mut` para isso porque `self` é uma referência mutável e também
precisamos poder alterar `worker`. Para cada `worker`, imprimimos uma mensagem
dizendo que essa instância específica de `Worker` está sendo encerrada e depois
chamamos `join` na thread dessa instância de `Worker`. Se a chamada a `join`
falhar, usamos `unwrap` para fazer o Rust entrar em pânico e iniciar um
encerramento abrupto.

Aqui está o erro que obtemos ao compilar esse código:

```console
{{#include ../listings/ch21-web-server/listing-21-22/output.txt}}
```

O erro nos diz que não podemos chamar `join` porque só temos um empréstimo
mutável de cada `worker` e `join` assume o ownership de seu argumento. Para
resolver esse problema, precisamos mover a thread para fora da instância de
`Worker` que é proprietária de `thread` para que `join` possa consumir a thread.
Uma maneira de fazer isso é adotar a mesma abordagem que adotamos na Listagem
18-15. Se `Worker` contivesse um `Option<thread::JoinHandle<()>>`, poderíamos
chamar o método `take` no `Option` para mover o valor para fora da variante
`Some` e deixar uma variante `None` em seu lugar. Em outras palavras, um
`Worker` em execução teria uma variante `Some` em `thread` e, quando quiséssemos
liberar os recursos de um `Worker`, substituiríamos `Some` por `None` para que o
`Worker` não tivesse uma thread para executar.

No entanto, o _único_ momento em que isso seria necessário seria ao descartar o
`Worker`. Em contrapartida, teríamos de lidar com um
`Option<thread::JoinHandle<()>>` em todo lugar em que acessássemos
`worker.thread`. O Rust idiomático usa bastante `Option`, mas, quando você se vê
envolvendo em um `Option` algo que sabe que sempre estará presente para
contornar um problema como esse, é uma boa ideia procurar abordagens
alternativas para tornar seu código mais limpo e menos propenso a erros.

Neste caso, existe uma alternativa melhor, o método `Vec::drain`. Ele aceita um
parâmetro de intervalo para especificar quais itens remover do vetor e retorna
um iterador desses itens. Passar a sintaxe de intervalo `..` removerá *todos* os
valores do vetor.

Assim, em `ThreadPool`, precisamos atualizar a implementação de `drop` desta
forma:

<Listing file-name="src/lib.rs">

```rust
{{#rustdoc_include ../listings/ch21-web-server/no-listing-04-update-drop-definition/src/lib.rs:here}}
```

</Listing>

Isso resolve o erro do compilador e não exige nenhuma outra alteração em nosso
código. Observe que, como drop pode ser chamado durante um pânico, o unwrap
também poderia entrar em pânico e causar um pânico duplo, que provoca uma falha
imediata do programa e encerra qualquer limpeza em andamento. Isso é aceitável
para um programa de exemplo, mas não é recomendado para código de produção.

### Sinalização para que as threads parem de aguardar tarefas

Com todas as alterações que fizemos, nosso código compila sem nenhum aviso. No
entanto, a má notícia é que esse código ainda não funciona como queremos. A
chave está na lógica das closures executadas pelas threads das instâncias de
`Worker`. No momento, chamamos `join`, mas isso não encerrará as threads porque
elas ficam para sempre em um `loop` procurando trabalhos. Se tentarmos descartar
nosso `ThreadPool` com a implementação atual de `drop`, a thread principal
ficará bloqueada para sempre, esperando que a primeira thread termine.

Para corrigir esse problema, precisaremos alterar em `ThreadPool` a
implementação de `drop` e depois alterar o laço de `Worker`.

Primeiro, em `ThreadPool`, alteraremos a implementação de `drop` para descartar
explicitamente o `sender` antes de esperar que as threads terminem. A Listagem
21-23 mostra as alterações em `ThreadPool` para descartar explicitamente
`sender`. Ao contrário do que ocorreu com a thread, aqui _de fato_ precisamos
usar um `Option` para poder mover `sender` para fora de `ThreadPool` com
`Option::take`.

<Listing number="21-23" file-name="src/lib.rs" caption="Descarte explícito de `sender` antes da junção das threads de `Worker`">

```rust,noplayground,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-23/src/lib.rs:here}}
```

</Listing>

Descartar `sender` fecha o canal, o que indica que não serão enviadas mais
mensagens. Quando isso acontecer, todas as chamadas a `recv` que as instâncias
de `Worker` fazem no laço infinito retornarão um erro. Na Listagem 21-24,
alteramos o laço de `Worker` para sair do laço de forma ordenada nesse caso, o
que significa que as threads terminarão quando, em `ThreadPool`, a implementação
de `drop` chamar `join` nelas.

<Listing number="21-24" file-name="src/lib.rs" caption="Saída explícita do laço quando `recv` retorna um erro">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-24/src/lib.rs:here}}
```

</Listing>

Para ver esse código em ação, vamos modificar `main` para aceitar apenas duas
requisições antes de encerrar o servidor de forma ordenada, como mostra a
Listagem 21-25.

<Listing number="21-25" file-name="src/main.rs" caption="Encerramento do servidor após atender a duas requisições saindo do laço">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/listing-21-25/src/main.rs:here}}
```

</Listing>

Você não gostaria que um servidor web do mundo real se encerrasse depois de
atender a apenas duas requisições. Esse código apenas demonstra que o
encerramento ordenado e a limpeza estão funcionando.

O método `take` é definido na trait `Iterator` e limita a iteração, no máximo,
aos dois primeiros itens. O `ThreadPool` sairá de escopo no fim de `main`, e a
implementação de `drop` será executada.

Inicie o servidor com `cargo run` e faça três requisições. A terceira requisição
deve resultar em erro e, no terminal, você deverá ver uma saída semelhante a
esta:

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-25
cargo run
curl http://127.0.0.1:7878
curl http://127.0.0.1:7878
curl http://127.0.0.1:7878
third request will error because server will have shut down
copy output below
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.41s
     Running `target/debug/hello`
Worker 0 got a job; executing.
Shutting down.
Shutting down worker 0
Worker 3 got a job; executing.
Worker 1 disconnected; shutting down.
Worker 2 disconnected; shutting down.
Worker 3 disconnected; shutting down.
Worker 0 disconnected; shutting down.
Shutting down worker 1
Shutting down worker 2
Shutting down worker 3
```

Talvez você veja os IDs de `Worker` e as mensagens impressas em uma ordem
diferente. Pelas mensagens, podemos ver como esse código funciona. As instâncias
de `Worker` 0 e 3 receberam as duas primeiras requisições. O servidor parou de
aceitar conexões depois da segunda conexão, e a implementação de `Drop` em
`ThreadPool` começa a ser executada antes mesmo de `Worker 3` começar seu
trabalho. Descartar o `sender` desconecta todas as instâncias de `Worker` e diz
a elas que encerrem sua execução. Cada instância de `Worker` imprime uma
mensagem ao se desconectar, e depois o pool de threads chama `join` para esperar
que cada thread de `Worker` termine.

Observe um aspecto interessante dessa execução em particular. O `ThreadPool`
descartou o `sender` e, antes de qualquer `Worker` receber um erro, tentamos
fazer a junção de `Worker 0`. Como `Worker 0` ainda não havia recebido um erro
de `recv`, a thread principal ficou bloqueada, esperando que `Worker 0`
terminasse. Enquanto isso, `Worker 3` recebeu um trabalho e depois todas as
threads receberam um erro. Quando `Worker 0` terminou, a thread principal
esperou que as demais instâncias de `Worker` terminassem. A essa altura, todas
já haviam saído de seus laços e parado.

Parabéns! Agora concluímos nosso projeto e temos um servidor web básico que usa
um pool de threads para responder de forma assíncrona. Somos capazes de realizar
um encerramento ordenado do servidor, que libera os recursos de todas as threads
do pool.

Aqui está o código completo para referência:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/no-listing-07-final-code/src/main.rs}}
```

</Listing>

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-07-final-code/src/lib.rs}}
```

</Listing>

Poderíamos fazer mais aqui! Se quiser continuar aprimorando este projeto, aqui
estão algumas ideias:

- Adicione mais documentação a `ThreadPool` e a seus métodos públicos.
- Adicione testes da funcionalidade da biblioteca.
- Substitua as chamadas a `unwrap` por um tratamento de erros mais robusto.
- Use `ThreadPool` para realizar alguma tarefa além de atender a requisições
  web.
- Encontre um crate de pool de threads no [crates.io](https://crates.io/) e
  implemente um servidor web semelhante usando esse crate. Depois, compare a API
  e a robustez dele com as do pool de threads que implementamos.

## Resumo

Muito bem! Você chegou ao fim do livro! Queremos agradecer por nos acompanhar
neste passeio pelo Rust. Agora você está pronto para implementar seus próprios
projetos em Rust e ajudar nos projetos de outras pessoas. Tenha em mente que há
uma comunidade acolhedora de outros Rustaceans que adorariam ajudar você com
quaisquer desafios que encontrar em sua jornada com o Rust.
