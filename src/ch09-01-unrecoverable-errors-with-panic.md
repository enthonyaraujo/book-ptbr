## Erros irrecuperáveis com `panic!`

Às vezes, algo dá errado no seu código e não há nada que você possa fazer a
respeito. Para esses casos, Rust tem a macro `panic!`. Na prática, há duas
maneiras de provocar um pânico: realizar uma ação que faça nosso código entrar
em pânico (como acessar uma posição além do fim de um array) ou chamar
explicitamente a macro `panic!`. Nos dois casos, provocamos um pânico no
programa. Por padrão, esses pânicos imprimem uma mensagem de falha, desenrolam e
limpam a pilha e encerram o programa. Por meio de uma variável de ambiente, você
também pode fazer com que Rust exiba a pilha de chamadas quando ocorrer um
pânico, para facilitar a localização de sua origem.

> ### Desempilhamento ou interrupção em resposta a um pânico
>
> Por padrão, quando ocorre um pânico, o programa inicia o _desenrolamento da
> pilha_, o que significa que Rust percorre a pilha de volta e limpa os dados de
> cada função que encontra. No entanto, percorrer a pilha de volta e fazer a
> limpeza dá muito trabalho. Por isso, Rust permite que você escolha a
> alternativa de _abortar_ imediatamente, o que encerra o programa sem fazer a
> limpeza.
>
> Nesse caso, o sistema operacional terá que liberar a memória que o programa
> estava usando. Se no seu projeto você precisar que o binário resultante seja o
> menor possível, pode optar por abortar em vez de desenrolar a pilha em caso de
> pânico adicionando `panic = 'abort'` às seções `[profile]` apropriadas do
> arquivo _Cargo.toml_. Por exemplo, se quiser abortar em caso de pânico no modo
> de lançamento, adicione o seguinte:
>
> ```toml
> [profile.release]
> panic = 'abort'
> ```

Vamos experimentar chamar `panic!` em um programa simples:

<Listing file-name="src/main.rs">

```rust,should_panic,panics
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-01-panic/src/main.rs}}
```

</Listing>

Ao executar o programa, você verá algo assim:

```console
{{#include ../listings/ch09-error-handling/no-listing-01-panic/output.txt}}
```

A chamada a `panic!` produz a mensagem de erro contida nas duas últimas linhas.
A primeira linha mostra nossa mensagem de pânico e o local do código-fonte em
que ocorreu o pânico. A indicação _src/main.rs:2:5_ corresponde à segunda linha,
quinto caractere do nosso arquivo _src/main.rs_.

Nesse caso, a linha indicada faz parte do nosso código e, se formos até ela,
veremos a chamada à macro `panic!`. Em outros casos, a chamada a `panic!` pode
estar em um código que o nosso código chama, e o nome do arquivo e o número da
linha informados pela mensagem de erro indicarão o código de outra pessoa em que
a macro `panic!` é chamada, e não a linha do nosso código que acabou levando à
chamada a `panic!`.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-a-panic-backtrace"></a>

Podemos usar o histórico das chamadas às funções que levaram à chamada a
`panic!` para descobrir que parte do nosso código está causando o problema. Para
entender como usar um backtrace de `panic!`, vamos examinar outro exemplo e ver
o que acontece quando uma chamada a `panic!` vem de uma biblioteca por causa de
um bug no nosso código, em vez de vir de uma chamada direta à macro no nosso
código. A Listagem 9-1 contém um código que tenta acessar um índice de um vetor
fora do intervalo de índices válidos.

<Listing number="9-1" file-name="src/main.rs" caption="Tentativa de acessar um elemento além do fim de um vetor, o que provocará uma chamada a `panic!`">

```rust,should_panic,panics
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-01/src/main.rs}}
```

</Listing>

Aqui, estamos tentando acessar o 100º elemento do nosso vetor (que fica no
índice 99 porque a indexação começa em zero), mas o vetor tem apenas três
elementos. Nessa situação, Rust entrará em pânico. O uso de `[]` deveria
retornar um elemento, mas, se você passar um índice inválido, não haverá nenhum
elemento que Rust possa retornar aqui que seja correto.

Em C, tentar ler além do fim de uma estrutura de dados é um comportamento
indefinido. Você pode obter o que quer que esteja no local da memória que
corresponderia a esse elemento na estrutura de dados, mesmo que a memória não
pertença à estrutura. Isso se chama _leitura além dos limites do buffer_ e pode
levar a vulnerabilidades de segurança se um invasor conseguir manipular o índice
de modo a ler dados armazenados após a estrutura de dados aos quais não deveria
ter acesso.

Para proteger seu programa desse tipo de vulnerabilidade, se você tentar ler um
elemento em um índice inexistente, Rust interromperá a execução e se recusará a
continuar. Vamos experimentar e ver o que acontece:

```console
{{#include ../listings/ch09-error-handling/listing-09-01/output.txt}}
```

Esse erro aponta para a linha 4 do nosso _main.rs_, em que tentamos acessar o
índice 99 do vetor em `v`.

A linha `note:` nos informa que podemos definir a variável de ambiente
`RUST_BACKTRACE` para obter um backtrace do que exatamente aconteceu para causar
o erro. Um _backtrace_ é uma lista de todas as funções chamadas até chegarmos a
esse ponto. Os backtraces em Rust funcionam como em outras linguagens. O segredo
para ler o backtrace é começar de cima e ler até encontrar arquivos que você
escreveu. Foi ali que o problema se originou. As linhas acima desse ponto são
código que o seu código chamou. As linhas abaixo são código que chamou o seu
código. Essas linhas anteriores e posteriores podem incluir código do núcleo de
Rust, código da biblioteca padrão ou crates que você esteja usando. Vamos tentar
obter um backtrace definindo a variável de ambiente `RUST_BACKTRACE` com
qualquer valor diferente de `0`. A Listagem 9-2 mostra uma saída semelhante à
que você verá.

<!-- manual-regeneration
cd listings/ch09-error-handling/listing-09-01
RUST_BACKTRACE=1 cargo run
copy the backtrace output below
check the backtrace number mentioned in the text below the listing
-->

<Listing number="9-2" caption="O backtrace gerado por uma chamada a `panic!`, exibido quando a variável de ambiente `RUST_BACKTRACE` está definida">

```console
$ RUST_BACKTRACE=1 cargo run
thread 'main' panicked at src/main.rs:4:6:
index out of bounds: the len is 3 but the index is 99
stack backtrace:
   0: rust_begin_unwind
             at /rustc/4d91de4e48198da2e33413efdcd9cd2cc0c46688/library/std/src/panicking.rs:692:5
   1: core::panicking::panic_fmt
             at /rustc/4d91de4e48198da2e33413efdcd9cd2cc0c46688/library/core/src/panicking.rs:75:14
   2: core::panicking::panic_bounds_check
             at /rustc/4d91de4e48198da2e33413efdcd9cd2cc0c46688/library/core/src/panicking.rs:273:5
   3: <usize as core::slice::index::SliceIndex<[T]>>::index
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/core/src/slice/index.rs:274:10
   4: core::slice::index::<impl core::ops::index::Index<I> for [T]>::index
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/core/src/slice/index.rs:16:9
   5: <alloc::vec::Vec<T,A> as core::ops::index::Index<I>>::index
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/alloc/src/vec/mod.rs:3361:9
   6: panic::main
             at ./src/main.rs:4:6
   7: core::ops::function::FnOnce::call_once
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/core/src/ops/function.rs:250:5
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
```

</Listing>

É muita informação! A saída exata que você verá pode variar de acordo com seu
sistema operacional e sua versão de Rust. Para obter backtraces com essas
informações, os símbolos de depuração precisam estar habilitados. Os símbolos de
depuração são habilitados por padrão quando se usa `cargo build` ou `cargo run`
sem a opção `--release`, como fizemos aqui.

Na saída da Listagem 9-2, a linha 6 do backtrace aponta para a linha do nosso
projeto que está causando o problema, a linha 4 de _src/main.rs_. Se não
quisermos que nosso programa entre em pânico, devemos começar a investigação no
local indicado pela primeira linha que mencione um arquivo que escrevemos. Na
Listagem 9-1, em que escrevemos deliberadamente um código que entraria em
pânico, a maneira de resolver o problema é não solicitar um elemento fora do
intervalo de índices do vetor. Quando seu código entrar em pânico no futuro,
você precisará descobrir que ação o código está realizando e com quais valores
para provocar o pânico, e o que o código deveria fazer em vez disso.

Voltaremos a falar de `panic!` e de quando devemos ou não usar `panic!` para
tratar condições de erro na seção [“Usar `panic!` ou não usar
`panic!`”][to-panic-or-not-to-panic]<!-- ignore --> mais adiante neste capítulo.
A seguir, veremos como nos recuperar de um erro usando `Result`.

[to-panic-or-not-to-panic]: ch09-03-to-panic-or-not-to-panic.html#to-panic-or-not-to-panic
