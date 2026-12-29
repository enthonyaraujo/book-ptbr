## Pacotes e crates

As primeiras partes do sistema de módulos que abordaremos são os pacotes e os
crates.

Um _crate_ é a menor quantidade de código que o compilador do Rust considera de
cada vez. Mesmo que você execute `rustc` em vez de `cargo` e passe um único
arquivo de código-fonte (como fizemos lá em [“Fundamentos dos programas em
Rust”][basics]<!-- ignore
--> no Capítulo 1), o compilador considera esse arquivo um crate. Os crates
podem conter módulos, e os módulos podem ser definidos em outros arquivos que
são compilados com o crate, como veremos nas próximas seções.

Um crate pode ter uma de duas formas: um crate binário ou um crate de
biblioteca. Os _crates binários_ são programas que você pode compilar para gerar
um executável que poderá rodar, como um programa de linha de comando ou um
servidor. Cada um deve ter uma função chamada `main` que define o que acontece
quando o executável é iniciado. Todos os crates que criamos até agora foram
crates binários.

Os _crates de biblioteca_ não têm uma função `main` e sua compilação não gera um
executável. Em vez disso, definem funcionalidades destinadas ao compartilhamento
entre vários projetos. Por exemplo, o crate `rand` que usamos no [Capítulo
2][rand]<!-- ignore --> oferece uma funcionalidade que gera números aleatórios.
Na maioria das vezes, quando os Rustaceans dizem “crate”, referem-se a um crate
de biblioteca e usam “crate” como sinônimo do conceito geral de “biblioteca” em
programação.

A _raiz do crate_ é o arquivo-fonte que serve de ponto de partida para o
compilador do Rust e constitui o módulo raiz do crate (explicaremos os módulos
em profundidade em [“Controle de escopo e privacidade com
módulos”][modules]<!-- ignore -->).

Um _pacote_ é um conjunto de um ou mais crates que oferece um conjunto de
funcionalidades. Um pacote contém um arquivo _Cargo.toml_ que descreve como
compilar esses crates. Na verdade, o Cargo é um pacote que contém o crate
binário da ferramenta de linha de comando que você vem usando para compilar o
código. O pacote do Cargo também contém um crate de biblioteca do qual o crate
binário depende. Outros projetos podem depender do crate de biblioteca do Cargo
para usar a mesma lógica que a ferramenta de linha de comando do Cargo utiliza.

Um pacote pode conter quantos crates binários você quiser, mas no máximo um
crate de biblioteca. Um pacote deve conter pelo menos um crate, seja ele de
biblioteca ou binário.

Vamos examinar o que acontece quando criamos um pacote. Primeiro, digitamos o
comando `cargo new my-project`:

```console
$ cargo new my-project
     Created binary (application) `my-project` package
$ ls my-project
Cargo.toml
src
$ ls my-project/src
main.rs
```

Depois de executar `cargo new my-project`, usamos `ls` para ver o que o Cargo
cria. No diretório _my-project_, há um arquivo _Cargo.toml_, portanto temos um
pacote. Há também um diretório _src_ que contém _main.rs_. Abra _Cargo.toml_ no
editor de texto e observe que não há menção a _src/main.rs_. O Cargo segue a
convenção de que _src/main.rs_ é a raiz de um crate binário com o mesmo nome do
pacote. Da mesma forma, o Cargo sabe que, se o diretório do pacote contém
_src/lib.rs_, o pacote contém um crate de biblioteca com o mesmo nome do pacote,
e _src/lib.rs_ é a raiz desse crate. O Cargo passa os arquivos raiz dos crates
para `rustc` compilar a biblioteca ou o binário.

Aqui, temos um pacote que contém apenas _src/main.rs_, o que significa que só
contém um crate binário chamado `my-project`. Se um pacote contém _src/main.rs_
e _src/lib.rs_, ele tem dois crates: um binário e uma biblioteca, ambos com o
mesmo nome do pacote. É possível ter vários crates binários em um pacote
colocando arquivos no diretório _src/bin_: cada arquivo será um crate binário
separado.

[basics]: ch01-02-hello-world.html#rust-program-basics
[modules]: ch07-02-defining-modules-to-control-scope-and-privacy.html
[rand]: ch02-00-guessing-game-tutorial.html#generating-a-random-number
