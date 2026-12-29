## Publicação de um crate no Crates.io

Já usamos pacotes do [crates.io](https://crates.io/)<!-- ignore --> como
dependências do nosso projeto, mas você também pode compartilhar seu código com
outras pessoas publicando seus próprios pacotes. O registro de crates do
[crates.io](https://crates.io/)<!-- ignore --> distribui o código-fonte dos seus
pacotes, por isso hospeda principalmente código aberto.

O Rust e o Cargo têm recursos que facilitam a localização e o uso do pacote que
você publicou. A seguir, falaremos sobre alguns desses recursos e depois
explicaremos como publicar um pacote.

### Como escrever comentários de documentação úteis

Documentar seus pacotes com precisão ajudará outros usuários a saber como e
quando usá-los, por isso vale a pena investir tempo na escrita da documentação.
No Capítulo 3, discutimos como comentar código Rust usando duas barras, `//`. O
Rust também tem um tipo específico de comentário para documentação,
convenientemente chamado de _comentário de documentação_, que gera documentação
em HTML. O HTML exibe o conteúdo dos comentários de documentação dos itens da
API pública destinados a programadores interessados em saber como _usar_ seu
crate, em vez de como ele é _implementado_.

Comentários de documentação usam três barras, `///`, em vez de duas e aceitam a
notação Markdown para formatar o texto. Coloque os comentários de documentação
imediatamente antes do item que documentam. A Listagem 14-1 mostra comentários
de documentação para uma função `add_one` em um crate chamado `my_crate`.

<Listing number="14-1" file-name="src/lib.rs" caption="Um comentário de documentação para uma função">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-01/src/lib.rs}}
```

</Listing>

Aqui, descrevemos o que a função `add_one` faz, iniciamos uma seção com o título
`Examples` e depois fornecemos um código que demonstra como usar a função
`add_one`. Podemos gerar a documentação HTML a partir desse comentário de
documentação executando `cargo doc`. Esse comando executa a ferramenta `rustdoc`
distribuída com o Rust e coloca a documentação HTML gerada no diretório
_target/doc_.

Para maior comodidade, executar `cargo doc --open` gerará o HTML da documentação
do crate atual (bem como a documentação de todas as dependências do crate) e
abrirá o resultado em um navegador web. Navegue até a função `add_one` e você
verá como o texto dos comentários de documentação é renderizado, como mostra a
Figura 14-1.

<img alt="Documentação HTML renderizada da função `add_one` de `my_crate`" src="img/trpl14-01.png" class="center" />

<span class="caption">Figura 14-1: A documentação HTML da função `add_one`</span>

#### Seções de uso comum

Usamos o título Markdown `# Examples` na Listagem 14-1 para criar uma seção no
HTML com o título “Examples”. Veja algumas outras seções que os autores de
crates costumam usar na documentação:

- **Pânicos**: São os cenários em que a função documentada pode entrar em
  pânico. Quem chama a função e não quer que seu programa entre em pânico deve
  se certificar de não a chamar nessas situações.
- **Erros**: Se a função retorna um `Result`, descrever os tipos de erro que
  podem ocorrer e as condições que podem fazer com que esses erros sejam
  retornados pode ajudar quem chama a função a escrever código para tratar os
  diferentes tipos de erro de maneiras distintas.
- **Segurança**: Se a chamada à função for `unsafe` (discutiremos código
  inseguro no Capítulo 20), deve haver uma seção que explique por que a função é
  insegura e aborde os invariantes que a função espera que sejam mantidos por
  quem a chama.

A maioria dos comentários de documentação não precisa de todas essas seções, mas
essa é uma boa lista de verificação para lembrar quais aspectos do seu código os
usuários terão interesse em conhecer.

#### Documentation Comments as Tests

Adicionar blocos de código de exemplo aos comentários de documentação pode
ajudar a demonstrar como usar a biblioteca e traz um benefício adicional:
executar `cargo test` executará os exemplos de código da documentação como
testes! Nada melhor do que uma documentação com exemplos. Mas nada pior do que
exemplos que não funcionam porque o código mudou desde que a documentação foi
escrita. Se executarmos `cargo test` com a documentação da função `add_one` da
Listagem 14-1, veremos uma seção nos resultados dos testes parecida com esta:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/listing-14-01/
cargo test
copy just the doc-tests section below
-->

```text
   Doc-tests my_crate

running 1 test
test src/lib.rs - add_one (line 5) ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.27s
```

Agora, se alterarmos a função ou o exemplo de modo que o `assert_eq!` do exemplo
entre em pânico e executarmos `cargo test` novamente, veremos que os testes de
documentação detectam que o exemplo e o código estão fora de sincronia!

<!-- Old headings. Do not remove or links may break. -->

<a id="commenting-contained-items"></a>

#### Comentários sobre o item que os contém

O estilo de comentário de documentação `//!` adiciona documentação ao item que
*contém* os comentários em vez de aos itens que *se seguem* aos comentários.
Normalmente, usamos esses comentários de documentação dentro do arquivo raiz do
crate (_src/lib.rs_ por convenção) ou dentro de um módulo para documentar o
crate ou o módulo como um todo.

Por exemplo, para adicionar documentação que descreva a finalidade do crate
`my_crate`, que contém a função `add_one`, adicionamos comentários de
documentação que começam com `//!` ao início do arquivo _src/lib.rs_, como
mostra a Listagem 14-2.

<Listing number="14-2" file-name="src/lib.rs" caption="A documentação do crate `my_crate` como um todo">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-02/src/lib.rs:here}}
```

</Listing>

Observe que não há código depois da última linha que começa com `//!`. Como
começamos os comentários com `//!` em vez de `///`, estamos documentando o item
que contém esse comentário em vez de um item que vem depois dele. Nesse caso, o
item é o arquivo _src/lib.rs_, que é a raiz do crate. Esses comentários
descrevem o crate inteiro.

Quando executarmos `cargo doc --open`, esses comentários aparecerão na página
inicial da documentação de `my_crate` acima da lista de itens públicos do crate,
como mostra a Figura 14-2.

Os comentários de documentação dentro de itens são especialmente úteis para
descrever crates e módulos. Use-os para explicar a finalidade geral do item que
os contém e ajudar seus usuários a entender a organização do crate.

<img alt="Documentação HTML renderizada com um comentário para o crate como um todo" src="img/trpl14-02.png" class="center" />

<span class="caption">Figura 14-2: A documentação renderizada de `my_crate`, incluindo o comentário
que descreve o crate como um todo</span>

<!-- Old headings. Do not remove or links may break. -->

<a id="exporting-a-convenient-public-api-with-pub-use"></a>

### Exporting a Convenient Public API

A estrutura da sua API pública é um aspecto importante a considerar ao publicar
um crate. As pessoas que usam seu crate estão menos familiarizadas com a
estrutura do que você e podem ter dificuldade para encontrar as partes que
querem usar se o crate tiver uma grande hierarquia de módulos.

No Capítulo 7, vimos como tornar itens públicos usando a palavra-chave `pub` e
como trazer itens para um escopo com a palavra-chave `use`. No entanto, a
estrutura que faz sentido para você durante o desenvolvimento de um crate talvez
não seja muito conveniente para seus usuários. Talvez você queira organizar suas
structs em uma hierarquia com vários níveis, mas então as pessoas que quiserem
usar um tipo que você definiu em um nível profundo da hierarquia poderão ter
dificuldade até para descobrir que esse tipo existe. Também podem se incomodar
por ter que digitar `use
my_crate::some_module::another_module::UsefulType;` em vez de `use
my_crate::UsefulType;`.

A boa notícia é que, se a estrutura _não_ for conveniente para outras pessoas
usarem a partir de outra biblioteca, você não precisa alterar sua organização
interna. Em vez disso, pode reexportar itens para criar uma estrutura pública
diferente da estrutura privada usando `pub use`. *Reexportar* consiste em pegar
um item público em um local e torná-lo público em outro, como se tivesse sido
definido nesse outro local.

Por exemplo, digamos que tenhamos criado uma biblioteca chamada `art` para
modelar conceitos artísticos. Nessa biblioteca há dois módulos, um módulo
`kinds` que contém dois enums chamados `PrimaryColor` e `SecondaryColor` e um
módulo `utils` que contém uma função chamada `mix`, como mostra a Listagem 14-3.

<Listing number="14-3" file-name="src/lib.rs" caption="Uma biblioteca `art` com itens organizados nos módulos `kinds` e `utils`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-03/src/lib.rs:here}}
```

</Listing>

A Figura 14-3 mostra como ficaria a página inicial da documentação desse crate
gerada por `cargo doc`.

<img alt="Documentação renderizada do crate `art` que lista os módulos `kinds` e `utils`" src="img/trpl14-03.png" class="center" />

<span class="caption">Figura 14-3: A página inicial da documentação de `art` que lista os módulos
`kinds` e `utils`</span>

Observe que os tipos `PrimaryColor` e `SecondaryColor` não aparecem na página
inicial, tampouco a função `mix`. Precisamos clicar em `kinds` e `utils` para
vê-los.

Outro crate que dependa dessa biblioteca precisaria de instruções `use` que
trouxessem os itens de `art` para o escopo, especificando a estrutura de módulos
definida atualmente. A Listagem 14-4 mostra um exemplo de um crate que usa os
itens `PrimaryColor` e `mix` do crate `art`.

<Listing number="14-4" file-name="src/main.rs" caption="Um crate que usa os itens do crate `art` com sua estrutura interna exportada">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-04/src/main.rs}}
```

</Listing>

O autor do código da Listagem 14-4, que usa o crate `art`, teve que descobrir
que `PrimaryColor` está no módulo `kinds` e `mix` está no módulo `utils`. A
estrutura de módulos do crate `art` é mais relevante para os desenvolvedores que
trabalham no crate `art` do que para quem o usa. A estrutura interna não contém
nenhuma informação útil para quem tenta entender como usar o crate `art`. Pelo
contrário, gera confusão porque os desenvolvedores que o usam precisam descobrir
onde procurar e especificar os nomes dos módulos nas instruções `use`.

Para remover a organização interna da API pública, podemos modificar o código do
crate `art` da Listagem 14-3 e adicionar instruções `pub use` para reexportar os
itens no nível superior, como mostra a Listagem 14-5.

<Listing number="14-5" file-name="src/lib.rs" caption="Adição de instruções `pub use` para reexportar itens">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-05/src/lib.rs:here}}
```

</Listing>

A documentação da API que `cargo doc` gera para esse crate agora listará as
reexportações e os links para elas na página inicial, como mostra a Figura 14-4,
facilitando a localização dos tipos `PrimaryColor` e `SecondaryColor` e da
função `mix`.

<img alt="Documentação renderizada do crate `art` com as reexportações na página inicial" src="img/trpl14-04.png" class="center" />

<span class="caption">Figura 14-4: A página inicial da documentação de `art` que lista as
reexportações</span>

Os usuários do crate `art` ainda podem ver e usar a estrutura interna da
Listagem 14-3 como demonstrado na Listagem 14-4 ou podem usar a estrutura mais
conveniente da Listagem 14-5, como mostra a Listagem 14-6.

<Listing number="14-6" file-name="src/main.rs" caption="Um programa que usa os itens reexportados do crate `art`">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-06/src/main.rs:here}}
```

</Listing>

Nos casos em que há muitos módulos aninhados, reexportar os tipos no nível
superior com `pub use` pode fazer uma diferença significativa na experiência de
quem usa o crate. Outro uso comum de `pub use` é reexportar definições de uma
dependência no crate atual para que as definições daquele crate façam parte da
API pública do seu crate.

Criar uma estrutura útil para a API pública é mais uma arte do que uma ciência,
e você pode fazer várias iterações até encontrar a API que funciona melhor para
seus usuários. Optar por `pub use` dá flexibilidade na maneira de estruturar o
crate internamente e desvincula essa estrutura interna do que você apresenta aos
usuários. Examine parte do código dos crates que você instalou para ver se a
estrutura interna difere da API pública.

### Configuração de uma conta no Crates.io

Antes de poder publicar qualquer crate, você precisa criar uma conta no
[crates.io](https://crates.io/)<!-- ignore --> e obter um token de API. Para
isso, visite a página inicial do [crates.io](https://crates.io/)<!-- ignore -->
e entre com uma conta do GitHub. (Atualmente, a conta do GitHub é obrigatória,
mas o site poderá oferecer outras formas de criar uma conta no futuro.) Depois
de entrar, acesse as configurações da sua conta em
[https://crates.io/me/](https://crates.io/me/)<!-- ignore --> e obtenha sua
chave de API. Em seguida, execute o comando `cargo login` e cole a chave de API
quando solicitado, assim:

```console
$ cargo login
abcdefghijklmnopqrstuvwxyz012345
```

Esse comando informará seu token de API ao Cargo e o armazenará localmente em
_~/.cargo/credentials.toml_. Observe que esse token é secreto. Não o compartilhe
com ninguém. Se, por algum motivo, você o compartilhar com alguém, deverá
revogá-lo e gerar um novo token no [crates.io](https://crates.io/)<!-- ignore
-->.

### Adição de metadados a um novo crate

Digamos que você tenha um crate que queira publicar. Antes de publicá-lo,
precisará adicionar alguns metadados à seção `[package]` do arquivo _Cargo.toml_
do crate.

Seu crate precisará de um nome exclusivo. Enquanto estiver trabalhando em um
crate localmente, você pode dar a ele o nome que quiser. No entanto, os nomes
dos crates no [crates.io](https://crates.io/)<!-- ignore --> são atribuídos por
ordem de chegada. Uma vez que um nome de crate tenha sido usado, ninguém mais
poderá publicar um crate com esse nome. Antes de tentar publicar um crate, faça
uma busca pelo nome que quer usar. Se o nome já tiver sido usado, você precisará
encontrar outro nome e editar o campo `name` do arquivo _Cargo.toml_ na seção
`[package]` para usar o novo nome na publicação, assim:

<span class="filename">Nome do arquivo: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
```

Mesmo que tenha escolhido um nome exclusivo, se executar `cargo publish` para
publicar o crate neste momento, você receberá um aviso e depois um erro:

<!-- manual-regeneration
Create a new package with an unregistered name, making no further modifications
  to the generated package, so it is missing the description and license fields.
cargo publish
copy just the relevant lines below
-->

```console
$ cargo publish
    Updating crates.io index
warning: manifest has no description, license, license-file, documentation, homepage or repository.
See https://doc.rust-lang.org/cargo/reference/manifest.html#package-metadata for more info.
--snip--
error: failed to publish to registry at https://crates.io

Caused by:
  the remote server responded with an error (status 400 Bad Request): missing or empty metadata fields: description, license. Please see https://doc.rust-lang.org/cargo/reference/manifest.html for more information on configuring these fields
```

Isso resulta em um erro porque faltam algumas informações essenciais. Uma
descrição e uma licença são obrigatórias para que as pessoas saibam o que seu
crate faz e sob que condições podem usá-lo. Em _Cargo.toml_, adicione uma
descrição de apenas uma ou duas frases, pois ela aparecerá junto com seu crate
nos resultados de busca. Para o campo `license`, você precisa fornecer um _valor
de identificador de licença_. O [Software Package Data Exchange (SPDX) da Linux
Foundation][spdx] lista os identificadores que você pode usar para esse valor.
Por exemplo, para especificar que licenciou seu crate sob a licença MIT,
adicione o identificador `MIT`:

<span class="filename">Nome do arquivo: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
license = "MIT"
```

Se quiser usar uma licença que não apareça no SPDX, você precisa colocar o texto
dessa licença em um arquivo, incluir o arquivo no projeto e depois usar
`license-file` para especificar o nome desse arquivo em vez de usar a chave
`license`.

Orientar você sobre qual licença é adequada para seu projeto está fora do escopo
deste livro. Muitas pessoas na comunidade Rust licenciam seus projetos da mesma
forma que o Rust, usando a licença dupla `MIT OR Apache-2.0`. Essa prática
demonstra que você também pode especificar vários identificadores de licença
separados por `OR` para ter várias licenças para seu projeto.

Com um nome exclusivo, a versão, sua descrição e uma licença adicionados, o
arquivo _Cargo.toml_ de um projeto pronto para publicação poderia ficar assim:

<span class="filename">Nome do arquivo: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
version = "0.1.0"
edition = "2024"
description = "A fun game where you guess what number the computer has chosen."
license = "MIT OR Apache-2.0"

[dependencies]
```

[A documentação do Cargo](https://doc.rust-lang.org/cargo/) descreve outros
metadados que você pode especificar para garantir que outras pessoas possam
descobrir e usar seu crate com mais facilidade.

### Publicação no Crates.io

Agora que você criou uma conta, salvou seu token de API, escolheu um nome para
seu crate e especificou os metadados obrigatórios, está pronto para publicar!
Publicar um crate envia uma versão específica ao
[crates.io](https://crates.io/)<!-- ignore --> para que outras pessoas possam
usá-la.

Tenha cuidado, porque uma publicação é _permanente_. A versão nunca poderá ser
sobrescrita, e o código não poderá ser excluído, exceto em determinadas
circunstâncias. Um dos principais objetivos do Crates.io é atuar como um arquivo
permanente de código para que as compilações de todos os projetos que dependem
de crates do [crates.io](https://crates.io/)<!-- ignore --> continuem
funcionando. Permitir a exclusão de versões tornaria impossível cumprir esse
objetivo. No entanto, não há limite para o número de versões de um crate que
você pode publicar.

Execute o comando `cargo publish` novamente. Agora ele deve ter sucesso:

<!-- manual-regeneration
go to some valid crate, publish a new version
cargo publish
copy just the relevant lines below
-->

```console
$ cargo publish
    Updating crates.io index
   Packaging guessing_game v0.1.0 (file:///projects/guessing_game)
    Packaged 6 files, 1.2KiB (895.0B compressed)
   Verifying guessing_game v0.1.0 (file:///projects/guessing_game)
   Compiling guessing_game v0.1.0
(file:///projects/guessing_game/target/package/guessing_game-0.1.0)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.19s
   Uploading guessing_game v0.1.0 (file:///projects/guessing_game)
    Uploaded guessing_game v0.1.0 to registry `crates-io`
note: waiting for `guessing_game v0.1.0` to be available at registry
`crates-io`.
You may press ctrl-c to skip waiting; the crate should be available shortly.
   Published guessing_game v0.1.0 at registry `crates-io`
```

Parabéns! Você acaba de compartilhar seu código com a comunidade Rust, e
qualquer pessoa pode adicionar facilmente seu crate como dependência de um
projeto.

### Publicação de uma nova versão de um crate existente

Quando tiver feito alterações no crate e estiver pronto para lançar uma nova
versão, altere o valor de `version` especificado no arquivo _Cargo.toml_ e
publique novamente. Use as [regras de versionamento semântico][semver] para
decidir qual é o número apropriado para a próxima versão com base nos tipos de
alterações que fez. Em seguida, execute `cargo publish` para enviar a nova
versão.

<!-- Old headings. Do not remove or links may break. -->

<a id="removing-versions-from-cratesio-with-cargo-yank"></a>
<a id="deprecating-versions-from-cratesio-with-cargo-yank"></a>

### Descontinuação de versões no Crates.io

Embora não seja possível remover versões anteriores de um crate, você pode
impedir que projetos futuros as adicionem como novas dependências. Isso é útil
quando uma versão de um crate não funciona por algum motivo. Nessas situações, o
Cargo permite retirar de circulação uma versão do crate.

_Retirar de circulação_ uma versão impede que novos projetos dependam dela e
permite que todos os projetos existentes que dependem dela continuem
funcionando. Essencialmente, retirar uma versão de circulação significa que
todos os projetos com um _Cargo.lock_ continuarão funcionando e que quaisquer
arquivos _Cargo.lock_ gerados no futuro não usarão a versão retirada.

Para retirar de circulação uma versão de um crate, no diretório do crate que
você publicou anteriormente, execute `cargo yank` e especifique qual versão quer
retirar. Por exemplo, se publicamos um crate chamado `guessing_game` na versão
1.0.1 e queremos retirá-la de circulação, executamos o seguinte no diretório do
projeto `guessing_game`:

<!-- manual-regeneration:
cargo yank carol-test --version 2.1.0
cargo yank carol-test --version 2.1.0 --undo
-->

```console
$ cargo yank --vers 1.0.1
    Updating crates.io index
        Yank guessing_game@1.0.1
```

Adicionando `--undo` ao comando, você também pode desfazer uma retirada e
permitir que projetos voltem a depender de uma versão:

```console
$ cargo yank --vers 1.0.1 --undo
    Updating crates.io index
      Unyank guessing_game@1.0.1
```

Retirar uma versão de circulação _não_ exclui nenhum código. Isso não pode, por
exemplo, excluir segredos enviados por engano. Se isso acontecer, você deve
redefinir esses segredos imediatamente.

[spdx]: https://spdx.org/licenses/
[semver]: https://semver.org/
