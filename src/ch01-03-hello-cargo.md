## Olá, Cargo!

O Cargo é o sistema de compilação e gerenciador de pacotes do Rust. A maioria
dos Rustaceans usa essa ferramenta para gerenciar seus projetos Rust porque o
Cargo cuida de muitas tarefas para você, como compilar o código, baixar as
bibliotecas das quais o código depende e compilar essas bibliotecas. (Chamamos
de _dependências_ as bibliotecas de que o código precisa.)

Os programas Rust mais simples, como o que escrevemos até agora, não têm
dependências. Se tivéssemos criado o projeto “Hello, world!” com o Cargo, ele
usaria apenas a parte do Cargo que cuida da compilação do código. À medida que
escrever programas Rust mais complexos, você adicionará dependências e, se
iniciar um projeto usando o Cargo, será muito mais fácil adicioná-las.

Como a grande maioria dos projetos Rust usa o Cargo, o restante deste livro
pressupõe que você também o esteja usando. O Cargo já vem instalado com o Rust
se você usou os instaladores oficiais apresentados na seção
[“Instalação”][installation]<!-- ignore -->. Se instalou o Rust por outros
meios, verifique se o Cargo está instalado digitando o seguinte no terminal:

```console
$ cargo --version
```

Se aparecer um número de versão, o Cargo está instalado! Se aparecer um erro,
como `command
not found`, consulte a documentação do método de instalação que usou para saber
como instalar o Cargo separadamente.

### Criação de um projeto com o Cargo

Vamos criar um projeto usando o Cargo e ver em que ele difere do nosso projeto
“Hello, world!” original. Volte ao diretório _projects_ (ou ao local onde
decidiu armazenar seu código). Em seguida, em qualquer sistema operacional,
execute:

```console
$ cargo new hello_cargo
$ cd hello_cargo
```

O primeiro comando cria um diretório e um projeto chamados _hello_cargo_. Demos
ao projeto o nome _hello_cargo_, e o Cargo cria os arquivos dele em um diretório
com o mesmo nome.

Entre no diretório _hello_cargo_ e liste os arquivos. Você verá que o Cargo
gerou dois arquivos e um diretório para nós: um arquivo _Cargo.toml_ e um
diretório _src_ com um arquivo _main.rs_ dentro dele.

O Cargo também inicializou um repositório Git com um arquivo _.gitignore_. Os
arquivos do Git não serão gerados se você executar `cargo new` dentro de um
repositório Git existente. Você pode alterar esse comportamento usando
`cargo new --vcs=git`.

> Note: O Git é um sistema de controle de versão muito usado. Você pode
> configurar `cargo new` para usar outro sistema de controle de versão ou nenhum
> com a opção `--vcs`. Execute `cargo new --help` para ver as opções
> disponíveis.

Abra _Cargo.toml_ no editor de texto de sua preferência. O conteúdo deve ser
semelhante ao código da Listagem 1-2.

<Listing number="1-2" file-name="Cargo.toml" caption="Conteúdo de *Cargo.toml* gerado por `cargo new`">

```toml
[package]
name = "hello_cargo"
version = "0.1.0"
edition = "2024"

[dependencies]
```

</Listing>

Este arquivo está no formato [_TOML_][toml]<!-- ignore -->
(_Tom’s Obvious, Minimal
Language_), que é o formato de configuração do Cargo.

A primeira linha, `[package]`, é o cabeçalho de uma seção e indica que as
instruções seguintes configuram um pacote. À medida que acrescentarmos
informações a esse arquivo, adicionaremos outras seções.

As três linhas seguintes definem as informações de configuração de que o Cargo
precisa para compilar seu programa: o nome, a versão e a edição do Rust a ser
usada. Falaremos sobre a chave `edition` no [Apêndice
E][appendix-e]<!-- ignore -->.

A última linha, `[dependencies]`, é o início de uma seção em que você pode
listar todas as dependências do projeto. Em Rust, os pacotes de código são
chamados de _crates_. Não precisaremos de outros crates neste projeto, mas
precisaremos deles no primeiro projeto do Capítulo 2, quando usaremos essa seção
de dependências.

Agora abra _src/main.rs_ e dê uma olhada:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
fn main() {
    println!("Hello, world!");
}
```

O Cargo gerou para você um programa “Hello, world!” igual ao que escrevemos na
Listagem 1-1! Até aqui, as diferenças entre nosso projeto e o projeto gerado
pelo Cargo são que o Cargo colocou o código no diretório _src_ e temos um
arquivo de configuração _Cargo.toml_ no diretório raiz.

O Cargo espera que os arquivos-fonte fiquem dentro do diretório _src_. O
diretório raiz do projeto é reservado para arquivos README, informações de
licença, arquivos de configuração e tudo o mais que não esteja relacionado ao
código. Usar o Cargo ajuda a organizar os projetos. Há um lugar para cada coisa,
e cada coisa está em seu lugar.

Se você iniciou um projeto que não usa o Cargo, como fizemos com o projeto
“Hello, world!”, pode convertê-lo em um projeto que use o Cargo. Mova o código
do projeto para o diretório _src_ e crie um arquivo _Cargo.toml_ apropriado. Uma
maneira fácil de obter esse arquivo _Cargo.toml_ é executar `cargo init`, que o
criará automaticamente para você.

### Compilação e execução de um projeto do Cargo

Agora vamos ver o que muda quando compilamos e executamos o programa “Hello,
world!” com o Cargo! No diretório _hello_cargo_, compile o projeto digitando o
seguinte comando:

```console
$ cargo build
   Compiling hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 2.85 secs
```

Esse comando cria um arquivo executável em _target/debug/hello_cargo_ (ou
_target\debug\hello_cargo.exe_ no Windows) em vez de criá-lo no diretório atual.
Como a compilação padrão é uma compilação de depuração, o Cargo coloca o binário
em um diretório chamado _debug_. Você pode executar o binário com este comando:

```console
$ ./target/debug/hello_cargo # or .\target\debug\hello_cargo.exe on Windows
Hello, world!
```

Se tudo correr bem, `Hello, world!` deverá aparecer no terminal. Executar `cargo
build` pela primeira vez também faz com que o Cargo crie um arquivo no diretório
raiz: _Cargo.lock_. Esse arquivo registra as versões exatas das dependências do
projeto. Este projeto não tem dependências, então o arquivo tem pouco conteúdo.
Você nunca precisará alterar esse arquivo manualmente. O Cargo gerencia o
conteúdo dele para você.

Acabamos de compilar um projeto com `cargo build` e de executá-lo com
`./target/debug/hello_cargo`, mas também podemos usar `cargo run` para compilar
o código e iniciar o executável resultante com um único comando:

```console
$ cargo run
    Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
     Running `target/debug/hello_cargo`
Hello, world!
```

Usar `cargo run` é mais conveniente do que ter de se lembrar de executar `cargo
build` e depois usar o caminho completo do binário. Por isso, a maioria dos
desenvolvedores usa `cargo
run`.

Observe que, desta vez, não vimos uma saída indicando que o Cargo estava
compilando `hello_cargo`. O Cargo identificou que os arquivos não haviam mudado
e, por isso, apenas executou o binário, sem recompilá-lo. Se você tivesse
modificado o código-fonte, o Cargo teria recompilado o projeto antes de
executá-lo, e você teria visto esta saída:

```console
$ cargo run
   Compiling hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 0.33 secs
     Running `target/debug/hello_cargo`
Hello, world!
```

O Cargo também oferece um comando chamado `cargo check`. Esse comando verifica
rapidamente se o código compila, mas não gera um executável:

```console
$ cargo check
   Checking hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 0.32 secs
```

Por que você não desejaria um executável? Muitas vezes, `cargo check` é bem mais
rápido que `cargo build` porque pula a etapa de geração do executável. Se você
verifica seu trabalho continuamente enquanto escreve o código, usar
`cargo check` permitirá saber mais rapidamente se o projeto continua compilando!
Por isso, muitos Rustaceans executam `cargo check` periodicamente enquanto
escrevem o programa para ter certeza de que ele compila. Depois, executam
`cargo build` quando estão prontos para usar o executável.

Vamos recapitular o que aprendemos até agora sobre o Cargo:

- Podemos criar um projeto usando `cargo new`.
- Podemos compilar um projeto usando `cargo build`.
- Podemos compilar e executar um projeto em uma única etapa usando `cargo run`.
- Podemos compilar um projeto sem gerar um binário para verificar se há erros
  usando `cargo check`.
- Em vez de salvar o resultado da compilação no mesmo diretório do código, o
  Cargo o armazena no diretório _target/debug_.

Outra vantagem de usar o Cargo é que os comandos são os mesmos em qualquer
sistema operacional. Portanto, a partir de agora, deixaremos de dar instruções
específicas para Linux e macOS de um lado e Windows de outro.

### Compilação para distribuição

Quando o projeto estiver enfim pronto para distribuição, você poderá usar
`cargo build
--release` para compilá-lo com otimizações. Esse comando criará um executável em
_target/release_ em vez de _target/debug_. As otimizações fazem o código Rust
rodar mais rápido, mas ativá-las aumenta o tempo de compilação do programa. É
por isso que há dois perfis diferentes: um para o desenvolvimento, quando você
quer recompilar com rapidez e frequência, e outro para a compilação do programa
final que entregará ao usuário, que não será recompilado repetidamente e que
deverá rodar o mais rápido possível. Se estiver medindo o tempo de execução do
código em um teste de desempenho, lembre-se de executar `cargo build --release`
e fazer o teste com o executável em _target/release_.

<!-- Old headings. Do not remove or links may break. -->
<a id="cargo-as-convention"></a>

### Como aproveitar as convenções do Cargo

Em projetos simples, o Cargo oferece poucas vantagens em relação ao uso
exclusivo do `rustc`, mas mostrará seu valor à medida que os programas se
tornarem mais complexos. Quando os programas passarem a ter vários arquivos ou
precisarem de uma dependência, será muito mais fácil deixar o Cargo coordenar a
compilação.

Embora o projeto `hello_cargo` seja simples, ele já usa boa parte das
ferramentas que você usará de fato no restante de sua carreira com Rust. Para
trabalhar em qualquer projeto existente, você pode usar os comandos a seguir
para obter o código com o Git, entrar no diretório do projeto e compilá-lo:

```console
$ git clone example.org/someproject
$ cd someproject
$ cargo build
```

Para saber mais sobre o Cargo, consulte [sua documentação][cargo].

## Resumo

Sua jornada com o Rust já começou muito bem! Neste capítulo, você aprendeu a:

- Instalar a versão estável mais recente do Rust usando `rustup`.
- Atualizar o Rust para uma versão mais recente.
- Abrir a documentação instalada localmente.
- Escrever e executar um programa “Hello, world!” usando `rustc` diretamente.
- Criar e executar um projeto usando as convenções do Cargo.

Este é um ótimo momento para criar um programa mais elaborado e se habituar a
ler e escrever código Rust. Por isso, no Capítulo 2, criaremos um jogo de
adivinhação. Se preferir começar aprendendo como funcionam os conceitos comuns
de programação em Rust, consulte o Capítulo 3 e depois volte ao Capítulo 2.

[installation]: ch01-01-installation.html#installation
[toml]: https://toml.io
[appendix-e]: appendix-05-editions.html
[cargo]: https://doc.rust-lang.org/cargo/
