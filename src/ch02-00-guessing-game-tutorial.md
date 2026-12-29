# Programação de um jogo de adivinhação

Vamos mergulhar no Rust desenvolvendo juntos um projeto prático! Este capítulo
apresenta alguns conceitos comuns do Rust ao mostrar como usá-los em um programa
real. Você aprenderá sobre `let`, `match`, métodos, funções associadas, crates
externos e muito mais! Nos próximos capítulos, exploraremos essas ideias em mais
detalhes. Neste capítulo, você praticará apenas os fundamentos.

Vamos implementar um problema clássico de programação para iniciantes: um jogo
de adivinhação. Ele funciona assim: o programa gera um número inteiro aleatório
entre 1 e 100. Em seguida, pede ao jogador que dê um palpite. Depois de receber
o palpite, o programa indica se o valor é baixo ou alto demais. Se o palpite
estiver correto, o jogo exibirá uma mensagem de parabéns e terminará.

## Configuração de um novo projeto

Para configurar um novo projeto, vá até o diretório _projects_ que você criou no
Capítulo 1 e crie um projeto com o Cargo, assim:

```console
$ cargo new guessing_game
$ cd guessing_game
```

O primeiro comando, `cargo new`, recebe o nome do projeto (`guessing_game`) como
primeiro argumento. O segundo comando muda para o diretório do novo projeto.

Veja o arquivo _Cargo.toml_ gerado:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial
rm -rf no-listing-01-cargo-new
cargo new no-listing-01-cargo-new --name guessing_game
cd no-listing-01-cargo-new
cargo run > output.txt 2>&1
cd ../../..
-->

<span class="filename">Nome do arquivo: Cargo.toml</span>

```toml
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/Cargo.toml}}
```

Como vimos no Capítulo 1, `cargo new` gera um programa “Hello, world!” para
você. Confira o arquivo _src/main.rs_:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/src/main.rs}}
```

Agora vamos compilar e executar esse programa “Hello, world!” em uma única etapa
com o comando `cargo run`:

```console
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/output.txt}}
```

O comando `run` é útil quando você precisa fazer iterações rápidas em um
projeto, como faremos neste jogo, testando rapidamente cada iteração antes de
passar para a próxima.

Abra novamente o arquivo _src/main.rs_. Você escreverá todo o código nesse
arquivo.

## Processamento de um palpite

A primeira parte do programa do jogo de adivinhação solicitará uma entrada ao
usuário, processará essa entrada e verificará se ela está no formato esperado.
Para começar, permitiremos que o jogador dê um palpite. Digite o código da
Listagem 2-1 em _src/main.rs_.

<Listing number="2-1" file-name="src/main.rs" caption="Código que recebe um palpite do usuário e o imprime">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:all}}
```

</Listing>

Esse código contém muitas informações, então vamos examiná-lo linha por linha.
Para obter a entrada do usuário e depois imprimir o resultado como saída,
precisamos trazer a biblioteca de entrada e saída `io` para o escopo. A
biblioteca `io` faz parte da biblioteca padrão, conhecida como `std`:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:io}}
```

Por padrão, o Rust traz para o escopo de todo programa um conjunto de itens
definidos na biblioteca padrão. Esse conjunto é chamado de _prelude_, e você
pode ver tudo o que ele contém [na documentação da biblioteca padrão][prelude].

Se um tipo que você quer usar não estiver no prelude, será preciso trazê-lo
explicitamente para o escopo com uma instrução `use`. A biblioteca `std::io`
oferece vários recursos úteis, entre eles a possibilidade de aceitar entradas do
usuário.

Como vimos no Capítulo 1, a função `main` é o ponto de entrada do programa:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:main}}
```

A sintaxe `fn` declara uma nova função, os parênteses, `()`, indicam que não há
parâmetros e a chave de abertura, `{`, inicia o corpo da função.

Como você também aprendeu no Capítulo 1, `println!` é uma macro que imprime uma
string na tela:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:print}}
```

Esse código imprime uma mensagem que apresenta o jogo e solicita uma entrada ao
usuário.

### Storing Values with Variables

Em seguida, criaremos uma _variável_ para armazenar a entrada do usuário, assim:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:string}}
```

Agora o programa está ficando interessante! Há muita coisa acontecendo nessa
pequena linha. Usamos a instrução `let` para criar a variável. Veja outro
exemplo:

```rust,ignore
let apples = 5;
```

Essa linha cria uma variável chamada `apples` e a vincula ao valor `5`. Em Rust,
as variáveis são imutáveis por padrão, ou seja, depois que damos um valor à
variável, esse valor não muda. Discutiremos esse conceito em detalhes na seção
[“Variáveis e mutabilidade”][variables-and-mutability]<!-- ignore --> do
Capítulo 3. Para tornar uma variável mutável, adicionamos `mut` antes do nome da
variável:

```rust,ignore
let apples = 5; // immutable
let mut bananas = 5; // mutable
```

> Note: A sintaxe `//` inicia um comentário que se estende até o fim da linha. O
> Rust ignora tudo o que está nos comentários. Discutiremos os comentários
> em mais detalhes no [Capítulo 3][comments]<!-- ignore -->.

Voltando ao programa do jogo de adivinhação, agora você sabe que `let mut guess`
introduzirá uma variável mutável chamada `guess`. O sinal de igual (`=`) diz ao
Rust que queremos vincular algo à variável agora. À direita do sinal de igual
está o valor ao qual `guess` é vinculada, que é o resultado da chamada a
`String::new`, uma função que retorna uma nova instância de `String`.
[`String`][string]<!-- ignore --> é um tipo de string fornecido pela biblioteca
padrão que representa um trecho de texto de tamanho expansível codificado em
UTF-8.

A sintaxe `::` na linha de `::new` indica que `new` é uma função associada ao
tipo `String`. Uma _função associada_ é uma função implementada em um tipo,
neste caso `String`. Essa função `new` cria uma nova string vazia. Você
encontrará uma função `new` em muitos tipos porque esse é um nome comum para uma
função que cria um novo valor de algum tipo.

Em suma, a linha `let mut guess = String::new();` criou uma variável mutável
que, no momento, está vinculada a uma nova instância vazia de `String`. Ufa!

### Como receber a entrada do usuário

Lembre-se de que incluímos a funcionalidade de entrada e saída da biblioteca
padrão com `use std::io;` na primeira linha do programa. Agora chamaremos a
função `stdin` do módulo `io`, o que nos permitirá lidar com a entrada do
usuário:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:read}}
```

Se não tivéssemos importado o módulo `io` com `use std::io;` no início do
programa, ainda poderíamos usar a função escrevendo essa chamada como
`std::io::stdin`. A função `stdin` retorna uma instância de
[`std::io::Stdin`][iostdin]<!-- ignore -->, um tipo que representa um
identificador de acesso à entrada padrão do terminal.

Em seguida, a linha `.read_line(&mut guess)` chama o método
[`read_line`][read_line]<!--
ignore --> no identificador de acesso à entrada padrão para obter a entrada do
usuário. Também passamos `&mut guess` como argumento para `read_line` para
indicar em qual string armazenar a entrada do usuário. O trabalho de `read_line`
consiste em receber tudo o que o usuário digitar na entrada padrão e acrescentar
esse conteúdo a uma string (sem sobrescrever o que ela já contém). Por isso,
passamos essa string como argumento. O argumento de tipo string precisa ser
mutável para que o método possa alterar o conteúdo da string.

O `&` indica que esse argumento é uma _referência_, que permite que várias
partes do código acessem um mesmo dado sem precisar copiá-lo várias vezes na
memória. As referências são um recurso complexo, e uma das grandes vantagens do
Rust é a segurança e a facilidade com que se podem usar referências. Você não
precisa conhecer muitos desses detalhes para terminar este programa. Por
enquanto, basta saber que, assim como as variáveis, as referências são imutáveis
por padrão. Portanto, para tornar a referência mutável, você precisa escrever
`&mut guess` em vez de `&guess`. (O Capítulo 4 explicará as referências com mais
profundidade.)

<!-- Old headings. Do not remove or links may break. -->

<a id="handling-potential-failure-with-the-result-type"></a>

### Handling Potential Failure with `Result`

Ainda estamos trabalhando nessa linha de código. Agora estamos discutindo uma
terceira linha de texto, mas observe que ela ainda faz parte de uma única linha
lógica de código. A próxima parte é este método:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:expect}}
```

Poderíamos ter escrito esse código assim:

```rust,ignore
io::stdin().read_line(&mut guess).expect("Failed to read line");
```

No entanto, é difícil ler uma linha longa, por isso é melhor dividi-la. Muitas
vezes é aconselhável inserir uma quebra de linha e outros espaços em branco para
ajudar a dividir linhas longas ao chamar um método com a sintaxe
`.method_name()`. Agora vamos discutir o que essa linha faz.

Como mencionamos, `read_line` coloca tudo o que o usuário digita na string que
passamos a ele, mas também retorna um valor `Result`. [`Result`][result]<!--
ignore --> é uma [_enumeração_][enums]<!-- ignore -->, frequentemente chamada de
_enum_, um tipo que pode estar em um de vários estados possíveis. Chamamos cada
estado possível de _variante_.

O [Capítulo 6][enums]<!-- ignore --> abordará os enums em mais detalhes. A
finalidade desses tipos `Result` é codificar informações sobre o tratamento de
erros.

As variantes de `Result` são `Ok` e `Err`. A variante `Ok` indica que a operação
foi bem-sucedida e contém o valor gerado com sucesso. A variante `Err` significa
que a operação falhou e contém informações sobre como ou por que ela falhou.

Os valores do tipo `Result`, como os de qualquer tipo, têm métodos definidos
para eles. Uma instância de `Result` tem um [método
`expect`][expect]<!-- ignore --> que você pode chamar. Se essa instância de
`Result` for um valor `Err`, o método `expect` fará com que o programa termine
abruptamente e exiba a mensagem que você passou como argumento para `expect`. Se
o método `read_line` retornar um `Err`, isso provavelmente será consequência de
um erro do sistema operacional subjacente. Se essa instância de `Result` for um
valor `Ok`, o método `expect` obterá o valor de retorno contido em `Ok` e
retornará apenas esse valor para que você possa usá-lo. Neste caso, esse valor é
o número de bytes da entrada do usuário.

Se você não chamar `expect`, o programa compilará, mas você receberá um aviso:

```console
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-02-without-expect/output.txt}}
```

O Rust avisa que você não usou o valor `Result` retornado por `read_line`,
indicando que o programa não tratou um possível erro.

A maneira correta de eliminar o aviso é de fato escrever código para tratar o
erro, mas, no nosso caso, queremos apenas que o programa termine abruptamente
quando ocorrer um problema. Por isso, podemos usar `expect`. Você aprenderá
sobre a recuperação de erros no [Capítulo 9][recover]<!-- ignore -->.

### Impressão de valores com os marcadores de posição de `println!`

Além da chave de fechamento, resta apenas uma linha para discutir no código que
temos até agora:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:print_guess}}
```

Essa linha imprime a string que agora contém a entrada do usuário. O par de
chaves `{}` é um marcador de posição: imagine `{}` como pequenas pinças de
caranguejo que seguram um valor no lugar. Ao imprimir o valor de uma variável, o
nome dela pode ficar entre as chaves. Ao imprimir o resultado da avaliação de
uma expressão, coloque chaves vazias na string de formatação e, depois dessa
string, uma lista de expressões separadas por vírgulas a serem impressas, na
mesma ordem, em cada marcador de posição com chaves vazias. A impressão de uma
variável e do resultado de uma expressão em uma única chamada a `println!`
ficaria assim:

```rust
let x = 5;
let y = 10;

println!("x = {x} and y + 2 = {}", y + 2);
```

Esse código imprimiria `x = 5 and y + 2 = 12`.

### Teste da primeira parte

Vamos testar a primeira parte do jogo de adivinhação. Execute-a usando
`cargo run`:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-01/
cargo clean
cargo run
input 6 -->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 6.44s
     Running `target/debug/guessing_game`
Guess the number!
Please input your guess.
6
You guessed: 6
```

A esta altura, a primeira parte do jogo está pronta: recebemos a entrada do
teclado e, em seguida, a imprimimos.

## Geração de um número secreto

Agora precisamos gerar um número secreto que o usuário tentará adivinhar. O
número secreto deve ser diferente a cada partida para que seja divertido jogar
mais de uma vez. Usaremos um número aleatório entre 1 e 100 para que o jogo não
seja difícil demais. O Rust ainda não inclui recursos para gerar números
aleatórios na biblioteca padrão. No entanto, a equipe do Rust disponibiliza o
[crate `rand`][randcrate] com essa funcionalidade.

<!-- Old headings. Do not remove or links may break. -->
<a id="using-a-crate-to-get-more-functionality"></a>

### Como ampliar a funcionalidade com um crate

Lembre-se de que um crate é uma coleção de arquivos de código-fonte Rust. O
projeto que estamos desenvolvendo é um crate binário, ou seja, um executável. O
crate `rand` é um crate de biblioteca, que contém código destinado ao uso em
outros programas e não pode ser executado por conta própria.

É na coordenação de crates externos que o Cargo realmente se destaca. Antes de
escrever código que use `rand`, precisamos modificar o arquivo _Cargo.toml_ para
incluir o crate `rand` como dependência. Abra esse arquivo agora e adicione a
linha a seguir ao final, abaixo do cabeçalho da seção `[dependencies]` que o
Cargo criou para você. Especifique `rand` exatamente como mostramos aqui, com
este número de versão, ou os exemplos de código deste tutorial poderão não
funcionar:

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:

* ch01-01-installation.md
* ch07-04-bringing-paths-into-scope-with-the-use-keyword.md
* ch14-03-cargo-workspaces.md
-->

<span class="filename">Nome do arquivo: Cargo.toml</span>

```toml
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-02/Cargo.toml:8:}}
```

No arquivo _Cargo.toml_, tudo o que vem depois de um cabeçalho faz parte da
seção correspondente, que se estende até o início de outra seção. Em
`[dependencies]`, você informa ao Cargo de quais crates externos seu projeto
depende e de quais versões desses crates precisa. Neste caso, especificamos o
crate `rand` com o especificador de versão semântica `0.10.1`. O Cargo entende o
[versionamento semântico][semver]<!-- ignore --> (às vezes chamado de _SemVer_),
um padrão para escrever números de versão. O especificador `0.10.1` é, na
verdade, uma forma abreviada de `^0.10.1`, que significa qualquer versão a
partir da 0.10.1 e anterior à 0.11.0.

O Cargo considera que essas versões têm APIs públicas compatíveis com a versão
0.10.1, e essa especificação garante que você obtenha a versão de correção mais
recente que ainda compile com o código deste capítulo. Não há garantia de que a
versão 0.11.0 ou qualquer versão posterior tenha a mesma API usada nos exemplos
a seguir.

Agora, sem mudar nada no código, vamos compilar o projeto, como mostra a
Listagem 2-2.

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
rm Cargo.lock
cargo clean
cargo build -->

<Listing number="2-2" caption="A saída da execução de `cargo build` após a adição do crate `rand` como dependência">

```console
$ cargo build
    Updating crates.io index
     Locking 8 packages to latest Rust 1.96.0 compatible versions
  Downloaded rand_core v0.10.1
  Downloaded chacha20 v0.10.1
  Downloaded rand v0.10.1
  Downloaded 3 crates (162.9KiB) in 0.59s
   Compiling libc v0.2.186
   Compiling rand_core v0.10.1
   Compiling getrandom v0.4.3
   Compiling cfg-if v1.0.4
   Compiling chacha20 v0.10.1
   Compiling rand v0.10.1
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 2.03s
```

</Listing>

Talvez você veja números de versão diferentes (mas todos serão compatíveis com o
código, graças ao SemVer!) e linhas diferentes (dependendo do sistema
operacional), e as linhas podem aparecer em outra ordem.

Quando incluímos uma dependência externa, o Cargo busca as versões mais recentes
de tudo o que essa dependência exige no _registro_, que é uma cópia de dados do
[Crates.io][cratesio]. O Crates.io é onde as pessoas do ecossistema Rust
publicam seus projetos Rust de código aberto para que outras pessoas possam
usá-los.

Depois de atualizar o registro, o Cargo verifica a seção `[dependencies]` e
baixa todos os crates listados que ainda não foram baixados. Neste caso, embora
tenhamos listado apenas `rand` como dependência, o Cargo também obteve outros
crates dos quais `rand` depende para funcionar. Depois de baixar os crates, o
Rust os compila e, em seguida, compila o projeto com as dependências
disponíveis.

Se você executar `cargo build` de novo imediatamente, sem fazer nenhuma
alteração, não verá outra saída além da linha `Finished`. O Cargo sabe que já
baixou e compilou as dependências e que você não alterou nada a respeito delas
no arquivo _Cargo.toml_. O Cargo também sabe que você não mudou nada no código,
por isso também não o recompila. Sem nada a fazer, ele simplesmente encerra a
execução.

Se você abrir o arquivo _src/main.rs_, fizer uma alteração trivial, salvar o
arquivo e compilar novamente, verá apenas duas linhas de saída:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
touch src/main.rs
cargo build -->

```console
$ cargo build
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.13s
```

Essas linhas mostram que o Cargo só atualiza a compilação com a pequena
alteração feita no arquivo _src/main.rs_. Suas dependências não mudaram, então o
Cargo sabe que pode reutilizar o que já baixou e compilou para elas.

<!-- Old headings. Do not remove or links may break. -->
<a id="ensuring-reproducible-builds-with-the-cargo-lock-file"></a>

#### Como garantir compilações reproduzíveis

O Cargo tem um mecanismo que garante que seja possível gerar novamente o mesmo
artefato toda vez que você ou qualquer outra pessoa compilar seu código: o Cargo
usará apenas as versões das dependências que você especificou até que indique o
contrário. Por exemplo, suponha que na próxima semana seja lançada a versão
0.10.2 do crate `rand` e que essa versão contenha a correção de um erro
importante, mas também uma regressão que fará seu código parar de funcionar.
Para lidar com isso, o Rust cria o arquivo _Cargo.lock_ na primeira vez que você
executa `cargo build`, de modo que agora temos esse arquivo no diretório
_guessing_game_.

Quando você compila um projeto pela primeira vez, o Cargo determina todas as
versões das dependências que atendem aos critérios e as grava no arquivo
_Cargo.lock_. Nas próximas vezes que compilar o projeto, o Cargo verá que o
arquivo _Cargo.lock_ existe e usará as versões especificadas nele em vez de
fazer todo o trabalho de determinar as versões novamente. Assim, você obtém
automaticamente uma compilação reproduzível. Em outras palavras, graças ao
arquivo _Cargo.lock_, seu projeto permanecerá na versão 0.10.1 até que você faça
uma atualização explícita. Como o arquivo _Cargo.lock_ é importante para que as
compilações sejam reproduzíveis, ele costuma ser incluído no controle de versão
junto com o restante do código do projeto.

#### Atualização de um crate para obter uma nova versão

Quando você _realmente_ quiser atualizar um crate, o Cargo oferece o comando
`update`, que ignorará o arquivo _Cargo.lock_ e determinará as versões mais
recentes que atendem às suas especificações em _Cargo.toml_. Em seguida, o Cargo
gravará essas versões no arquivo _Cargo.lock_. Caso contrário, por padrão, o
Cargo só procurará versões posteriores à 0.10.1 e anteriores à 0.11.0. Se o
crate `rand` tiver lançado as duas novas versões 0.10.2 e 0.999.0, você verá o
seguinte ao executar `cargo update`:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
cargo update
assuming there is a new version of rand; otherwise use another update
as a guide to creating the hypothetical output shown here -->

```console
$ cargo update
    Updating crates.io index
     Locking 1 package to latest Rust 1.96.0 compatible version
    Updating rand v0.10.1 -> v0.10.2 (available: v0.999.0)
```

O Cargo ignora a versão 0.999.0. A esta altura, você também notará uma alteração
no arquivo _Cargo.lock_ indicando que a versão do crate `rand` em uso agora é a
0.10.2. Para usar a versão 0.999.0 de `rand` ou qualquer versão da série
0.999._x_, você teria de atualizar o arquivo _Cargo.toml_ para que ficasse assim
(não faça essa alteração de fato, pois os exemplos a seguir pressupõem que você
esteja usando `rand` 0.10):

```toml
[dependencies]
rand = "0.999.0"
```

Na próxima vez que você executar `cargo build`, o Cargo atualizará o registro de
crates disponíveis e reavaliará os requisitos de `rand` de acordo com a nova
versão que você especificou.

Há muito mais a dizer sobre o [Cargo][doccargo]<!-- ignore --> e [seu
ecossistema][doccratesio]<!-- ignore -->, que discutiremos no Capítulo 14, mas,
por enquanto, isso é tudo o que você precisa saber. O Cargo facilita muito a
reutilização de bibliotecas, de modo que os Rustaceans podem escrever projetos
menores compostos de vários pacotes.

### Generating a Random Number

Vamos começar a usar `rand` para gerar um número a ser adivinhado. O próximo
passo é atualizar _src/main.rs_, como mostra a Listagem 2-3.

<Listing number="2-3" file-name="src/main.rs" caption="Adição de código para gerar um número aleatório">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-03/src/main.rs:all}}
```

</Listing>

Primeiro, adicionamos a linha `use rand::prelude::*;`. O módulo `prelude` contém
as partes mais usadas do crate `rand`, e `use` disponibiliza esses itens no
escopo do nosso programa.

Em seguida, adicionamos duas linhas no meio. Na primeira, chamamos a função
`rand::rng`, que nos fornece o gerador de números aleatórios específico que
vamos usar: um gerador local à thread de execução atual, cuja semente é
fornecida pelo sistema operacional. Depois, chamamos o método `random_range` no
gerador de números aleatórios. Esse método é definido pela trait `RngExt`, que
faz parte do módulo `rand::prelude` que trouxemos para o escopo com a instrução
`use
rand::prelude::*;`. O método `random_range` recebe uma expressão de intervalo
como argumento e gera um número aleatório nesse intervalo. O tipo de expressão
de intervalo que usamos aqui tem a forma `start..=end` e inclui os limites
inferior e superior, portanto precisamos especificar `1..=100` para solicitar um
número entre 1 e 100.

> Note: Não há como saber de antemão o que trazer para o escopo e quais métodos
> e funções chamar de um crate, por isso cada crate tem uma documentação
> com instruções de uso. Outro recurso interessante do Cargo é que
> executar o comando `cargo doc --open` gera localmente a documentação
> fornecida por todas as dependências e a abre no navegador. Se tiver
> interesse em outras funcionalidades do crate `rand`, por exemplo,
> execute `cargo doc --open` e clique em `rand` na barra lateral esquerda.

A segunda linha nova imprime o número secreto. Isso é útil durante o
desenvolvimento do programa para podermos testá-lo, mas vamos excluir essa linha
da versão final. O jogo não tem muita graça se o programa imprime a resposta
assim que começa!

Experimente executar o programa algumas vezes:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-03/
cargo run
4
cargo run
5
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.02s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 7
Please input your guess.
4
You guessed: 4

$ cargo run
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.02s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 83
Please input your guess.
5
You guessed: 5
```

Você deverá obter números aleatórios diferentes, todos entre 1 e 100. Se receber
avisos, pode ignorá-los com segurança. Se ocorrerem erros, verifique se há uma
linha `rand = "0.10.1"` no seu *Cargo.toml*, pois versões futuras de `rand`
podem ter uma API diferente, mas qualquer versão da série `0.10` deve funcionar
com o código deste capítulo.

## Comparing the Guess to the Secret Number

Agora que temos a entrada do usuário e um número aleatório, podemos compará-los.
A Listagem 2-4 mostra essa etapa. Observe que esse código ainda não compilará,
como explicaremos a seguir.

<Listing number="2-4" file-name="src/main.rs" caption="Tratamento dos possíveis valores de retorno da comparação entre dois números">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-04/src/main.rs:here}}
```

</Listing>

Primeiro, acrescentamos outra instrução `use`, trazendo para o escopo um tipo da
biblioteca padrão chamado `std::cmp::Ordering`. O tipo `Ordering` é outro enum e
tem as variantes `Less`, `Greater` e `Equal`. Esses são os três resultados
possíveis ao comparar dois valores.

Em seguida, acrescentamos ao final cinco linhas que usam o tipo `Ordering`. O
método `cmp` compara dois valores e pode ser chamado em qualquer coisa que possa
ser comparada. Ele recebe uma referência àquilo com que se quer fazer a
comparação: aqui, compara `guess` com `secret_number`. Depois, retorna uma
variante do enum `Ordering` que trouxemos para o escopo com a instrução `use`.
Usamos uma expressão [`match`][match]<!-- ignore --> para decidir o que fazer em
seguida com base na variante de `Ordering` retornada pela chamada a `cmp` com os
valores de `guess` e `secret_number`.

Uma expressão `match` é composta de _braços_. Um braço consiste em um _padrão_
com o qual se verifica a correspondência e no código que deve ser executado se o
valor fornecido a `match` corresponder ao padrão desse braço. O Rust recebe o
valor fornecido a `match` e examina o padrão de cada braço, um por vez. Os
padrões e a construção `match` são recursos poderosos do Rust: permitem
expressar diversas situações que o código pode encontrar e garantem que você
trate todas elas. Esses recursos serão abordados em detalhes nos capítulos 6 e
19, respectivamente.

Vamos examinar um exemplo com a expressão `match` que usamos aqui. Suponha que o
palpite do usuário seja 50 e o número secreto gerado aleatoriamente desta vez
seja 38.

Quando o código comparar 50 com 38, o método `cmp` retornará `Ordering::Greater`
porque 50 é maior que 38. A expressão `match` recebe o valor `Ordering::Greater`
e começa a verificar o padrão de cada braço. Ela examina o padrão do primeiro
braço, `Ordering::Less`, e vê que o valor `Ordering::Greater` não corresponde a
`Ordering::Less`, por isso ignora o código desse braço e passa para o próximo. O
padrão do braço seguinte é `Ordering::Greater`, que _de fato_ corresponde a
`Ordering::Greater`! O código associado a esse braço será executado e imprimirá
`Too big!` na tela. A expressão `match` termina na primeira correspondência
bem-sucedida, portanto, nesse cenário, não examinará o último braço.

No entanto, o código da Listagem 2-4 ainda não compilará. Vamos experimentar:

<!--
The error numbers in this output should be that of the code **WITHOUT** the
anchor or snip comments
-->

```console
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-04/output.txt}}
```

O ponto central da mensagem de erro é que há _tipos incompatíveis_. O Rust tem
um sistema de tipos forte e estático. No entanto, também conta com inferência de
tipos. Quando escrevemos `let mut guess = String::new()`, o Rust conseguiu
inferir que `guess` deveria ser uma `String` e não exigiu que escrevêssemos o
tipo. Já `secret_number` é de um tipo numérico. Vários tipos numéricos do Rust
admitem valores entre 1 e 100: `i32`, um número de 32 bits, `u32`, um número de
32 bits sem sinal, `i64`, um número de 64 bits, entre outros. A menos que se
especifique o contrário, o Rust usa `i32` por padrão, que é o tipo de
`secret_number`, a menos que você adicione em outro lugar informações de tipo
que levem o Rust a inferir um tipo numérico diferente. O erro ocorre porque o
Rust não consegue comparar uma string com um tipo numérico.

Em última análise, queremos converter a `String` que o programa lê como entrada
em um tipo numérico para podermos compará-la numericamente com o número secreto.
Para isso, adicionamos esta linha ao corpo da função `main`:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-03-convert-string-to-number/src/main.rs:here}}
```

A linha é:

```rust,ignore
let guess: u32 = guess.trim().parse().expect("Please type a number!");
```

Criamos uma variável chamada `guess`. Mas espere, o programa já não tem uma
variável chamada `guess`? Tem, mas, felizmente, o Rust permite sombrear o valor
anterior de `guess` com um novo valor. O _sombreamento_ permite reutilizar o
nome da variável `guess` em vez de nos obrigar a criar duas variáveis com nomes
distintos, como `guess_str` e `guess`, por exemplo. Abordaremos isso em mais
detalhes no [Capítulo 3][shadowing]<!-- ignore -->, mas, por enquanto, saiba que
esse recurso é usado com frequência quando se quer converter um valor de um tipo
para outro.

Vinculamos essa nova variável à expressão `guess.trim().parse()`. O `guess` da
expressão refere-se à variável `guess` original, que continha a entrada como uma
string. O método `trim` de uma instância de `String` elimina todos os espaços em
branco no início e no fim, o que precisamos fazer antes de converter a string
para um `u32`, que só pode conter dados numéricos. O usuário precisa pressionar
<kbd>enter</kbd> para atender à solicitação de `read_line` e dar seu palpite, o
que acrescenta um caractere de nova linha à string. Por exemplo, se o usuário
digitar <kbd>5</kbd> e pressionar <kbd>enter</kbd>, `guess` ficará assim: `5\n`.
O `\n` representa uma “nova linha”. (No Windows, pressionar <kbd>enter</kbd>
resulta em um retorno de carro e uma nova linha, `\r\n`.) O método `trim`
elimina `\n` ou `\r\n`, deixando apenas `5`.

O [método `parse` das strings][parse]<!-- ignore --> converte uma string para
outro tipo. Aqui, nós o usamos para converter uma string em um número.
Precisamos informar ao Rust o tipo numérico exato que queremos usando
`let guess: u32`. Os dois-pontos (`:`) após `guess` indicam ao Rust que
anotaremos o tipo da variável. O Rust tem alguns tipos numéricos nativos. O
`u32` que vemos aqui é um inteiro de 32 bits sem sinal. É uma boa escolha padrão
para um número positivo pequeno. Você conhecerá outros tipos numéricos no
[Capítulo 3][integers]<!-- ignore -->.

Além disso, a anotação `u32` neste programa de exemplo e a comparação com
`secret_number` fazem com que o Rust infira que `secret_number` também deve ser
um `u32`. Assim, agora a comparação será entre dois valores do mesmo tipo!

O método `parse` só funciona com caracteres que podem ser convertidos
logicamente em números e, por isso, pode facilmente causar erros. Se, por
exemplo, a string contivesse `A👍%`, não haveria como convertê-la em um número.
Como pode falhar, o método `parse` retorna um tipo `Result`, assim como o método
`read_line` (discutido anteriormente em [“Tratamento de possíveis falhas com
`Result`”](#handling-potential-failure-with-result)<!-- ignore -->). Trataremos
esse `Result` da mesma maneira, usando novamente o método `expect`. Se `parse`
retornar a variante `Err` de `Result` por não ter conseguido criar um número a
partir da string, a chamada a `expect` fará o jogo terminar abruptamente e
imprimirá a mensagem que fornecermos. Se `parse` conseguir converter a string em
um número, retornará a variante `Ok` de `Result`, e `expect` retornará o número
que queremos obter do valor `Ok`.

Vamos executar o programa agora:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/no-listing-03-convert-string-to-number/
touch src/main.rs
cargo run
  76
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.26s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 58
Please input your guess.
  76
You guessed: 76
Too big!
```

Ótimo! Mesmo com os espaços adicionados antes do palpite, o programa conseguiu
identificar que o usuário deu o palpite 76. Execute o programa algumas vezes
para verificar as diferenças de comportamento com diferentes tipos de entrada:
acerte o número, dê um palpite alto demais e dê um palpite baixo demais.

Agora a maior parte do jogo está funcionando, mas o usuário só pode dar um
palpite. Vamos mudar isso adicionando um laço!

## Como permitir vários palpites com um laço

A palavra-chave `loop` cria um laço infinito. Adicionaremos um laço para dar aos
usuários mais chances de adivinhar o número:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-04-looping/src/main.rs:here}}
```

Como você pode ver, movemos tudo a partir da solicitação do palpite para dentro
de um laço. Lembre-se de recuar cada linha dentro do laço em mais quatro espaços
e execute o programa novamente. Agora o programa pedirá outro palpite
indefinidamente, o que acaba introduzindo um novo problema. Parece que o usuário
não consegue sair!

O usuário sempre pode interromper o programa com o atalho de teclado
<kbd>ctrl</kbd>-<kbd>C</kbd>. Mas há outra forma de escapar desse monstro
insaciável, como mencionamos na discussão de `parse` em [“Comparação do palpite
com o número
secreto”](#comparing-the-guess-to-the-secret-number)<!-- ignore -->: se o
usuário digitar uma resposta que não seja um número, o programa terminará
abruptamente. Podemos aproveitar isso para permitir que o usuário saia, como
mostramos aqui:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/no-listing-04-looping/
touch src/main.rs
cargo run
(too small guess)
(too big guess)
(correct guess)
quit
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.23s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 59
Please input your guess.
45
You guessed: 45
Too small!
Please input your guess.
60
You guessed: 60
Too big!
Please input your guess.
59
You guessed: 59
You win!
Please input your guess.
quit

thread 'main' (6694925) panicked at src/main.rs:28:47:
Please type a number!: ParseIntError { kind: InvalidDigit }
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

Digitar `quit` encerrará o jogo, mas, como você perceberá, o mesmo acontecerá
com qualquer outra entrada que não seja um número. Isso está longe do ideal,
para dizer o mínimo. Queremos que o jogo também termine quando o jogador acertar
o número.

### Quitting After a Correct Guess

Vamos programar o jogo para terminar quando o usuário vencer, adicionando uma
instrução `break`:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-05-quitting/src/main.rs:here}}
```

Adicionar a linha `break` depois de `You win!` faz o programa sair do laço
quando o usuário acerta o número secreto. Sair do laço também significa sair do
programa, porque o laço é a última parte de `main`.

### Tratamento de entradas inválidas

Para refinar ainda mais o comportamento do jogo, em vez de encerrar abruptamente
o programa quando o usuário digitar algo que não seja um número, vamos fazer o
jogo ignorar essa entrada para que o usuário possa continuar dando palpites.
Podemos fazer isso alterando a linha em que `guess` é convertida de uma `String`
para um `u32`, como mostra a Listagem 2-5.

<Listing number="2-5" file-name="src/main.rs" caption="Como ignorar um palpite não numérico e pedir outro em vez de encerrar o programa abruptamente">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-05/src/main.rs:here}}
```

</Listing>

Substituímos a chamada a `expect` por uma expressão `match` para tratar o erro
em vez de encerrar o programa abruptamente quando ele ocorrer. Lembre-se de que
`parse` retorna um tipo `Result` e de que `Result` é um enum com as variantes
`Ok` e `Err`. Usamos aqui uma expressão `match`, como fizemos com o resultado
`Ordering` do método `cmp`.

Se `parse` conseguir converter a string em um número, retornará um valor `Ok`
que contém o número resultante. Esse valor `Ok` corresponderá ao padrão do
primeiro braço, e a expressão `match` simplesmente retornará o valor `num` que
`parse` produziu e colocou dentro do valor `Ok`. Esse número ficará exatamente
onde queremos, na nova variável `guess` que estamos criando.

Se `parse` _não_ conseguir converter a string em um número, retornará um valor
`Err` com mais informações sobre o erro. O valor `Err` não corresponde ao padrão
`Ok(num)` do primeiro braço de `match`, mas corresponde ao padrão `Err(_)` do
segundo braço. O sublinhado, `_`, é um valor que abrange todos os casos. Neste
exemplo, estamos dizendo que queremos uma correspondência com todos os valores
`Err`, independentemente das informações que contenham. Assim, o programa
executará o código do segundo braço, `continue`, que instrui o programa a passar
para a próxima iteração do `loop` e pedir outro palpite. Na prática, portanto, o
programa ignora todos os erros que `parse` possa encontrar!

Agora tudo no programa deve funcionar como esperado. Vamos experimentar:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-05/
cargo run
(too small guess)
(too big guess)
foo
(correct guess)
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.13s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 61
Please input your guess.
10
You guessed: 10
Too small!
Please input your guess.
99
You guessed: 99
Too big!
Please input your guess.
foo
Please input your guess.
61
You guessed: 61
You win!
```

Excelente! Com um último pequeno ajuste, terminaremos o jogo de adivinhação.
Lembre-se de que o programa ainda imprime o número secreto. Isso funcionou bem
para os testes, mas estraga o jogo. Vamos excluir o `println!` que exibe o
número secreto. A Listagem 2-6 mostra o código final.

<Listing number="2-6" file-name="src/main.rs" caption="Código completo do jogo de adivinhação">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-06/src/main.rs}}
```

</Listing>

A esta altura, você já criou o jogo de adivinhação com sucesso. Parabéns!

## Resumo

Este projeto foi uma maneira prática de apresentar a você muitos conceitos novos
do Rust: `let`, `match`, funções, o uso de crates externos e muito mais. Nos
próximos capítulos, você conhecerá esses conceitos em mais detalhes. O Capítulo
3 aborda conceitos presentes na maioria das linguagens de programação, como
variáveis, tipos de dados e funções, e mostra como usá-los em Rust. O Capítulo 4
explora o ownership, um recurso que diferencia o Rust de outras linguagens. O
Capítulo 5 discute structs e a sintaxe de métodos, e o Capítulo 6 explica como
funcionam os enums.

[prelude]: ../std/prelude/index.html
[variables-and-mutability]: ch03-01-variables-and-mutability.html#variables-and-mutability
[comments]: ch03-04-comments.html
[string]: ../std/string/struct.String.html
[iostdin]: ../std/io/struct.Stdin.html
[read_line]: ../std/io/struct.Stdin.html#method.read_line
[result]: ../std/result/enum.Result.html
[enums]: ch06-00-enums.html
[expect]: ../std/result/enum.Result.html#method.expect
[recover]: ch09-02-recoverable-errors-with-result.html
[randcrate]: https://crates.io/crates/rand
[semver]: http://semver.org
[cratesio]: https://crates.io/
[doccargo]: https://doc.rust-lang.org/cargo/
[doccratesio]: https://doc.rust-lang.org/cargo/reference/publishing.html
[match]: ch06-02-match.html
[shadowing]: ch03-01-variables-and-mutability.html#shadowing
[parse]: ../std/primitive.str.html#method.parse
[integers]: ch03-02-data-types.html#integer-types
