## Organização dos testes

Como mencionamos no início do capítulo, os testes são uma disciplina complexa, e
pessoas diferentes usam terminologias e formas de organização diferentes. A
comunidade Rust pensa nos testes em termos de duas categorias principais: testes
unitários e testes de integração. Os _testes unitários_ são pequenos e mais
específicos, testam um módulo por vez de forma isolada e podem testar interfaces
privadas. Os _testes de integração_ são inteiramente externos à biblioteca e
usam o código da mesma maneira que qualquer outro código externo, usando apenas
a interface pública e podendo exercitar vários módulos por teste.

Escrever os dois tipos de teste é importante para garantir que as partes da sua
biblioteca estejam fazendo o que você espera delas, tanto separadamente quanto
em conjunto.

### Testes unitários

O objetivo dos testes unitários é testar cada unidade de código isoladamente do
restante do código para identificar rapidamente onde o código está funcionando
como esperado e onde não está. Você colocará os testes unitários no diretório
_src_, em cada arquivo junto com o código que eles testam. A convenção é criar
em cada arquivo um módulo chamado `tests` para conter as funções de teste e
anotar o módulo com `cfg(test)`.

#### O módulo `tests` e `#[cfg(test)]`

A anotação `#[cfg(test)]` no módulo `tests` instrui o Rust a compilar e executar
o código de teste somente quando você executar `cargo test`, e não quando
executar `cargo
build`. Isso economiza tempo de compilação quando você quer apenas compilar a
biblioteca e poupa espaço no artefato resultante da compilação porque os testes
não são incluídos. Você verá que, como os testes de integração ficam em outro
diretório, eles não precisam da anotação `#[cfg(test)]`. No entanto, como os
testes unitários ficam nos mesmos arquivos que o código, você usará
`#[cfg(test)]` para especificar que eles não devem ser incluídos no resultado da
compilação.

Lembre-se de que, quando geramos o novo projeto `adder` na primeira seção deste
capítulo, o Cargo gerou este código para nós:

<span class="filename">Nome do arquivo: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-01/src/lib.rs}}
```

No módulo `tests` gerado automaticamente, o atributo `cfg` é uma abreviação de
_configuração_ e informa ao Rust que o item seguinte só deve ser incluído na
presença de determinada opção de configuração. Nesse caso, a opção de
configuração é `test`, fornecida pelo Rust para compilar e executar testes. Com
o uso do atributo `cfg`, o Cargo só compila nosso código de teste se executarmos
explicitamente os testes com `cargo test`. Isso inclui quaisquer funções
auxiliares que possam estar dentro desse módulo, além das funções anotadas com
`#[test]`.

<!-- Old headings. Do not remove or links may break. -->

<a id="testing-private-functions"></a>

#### Testes de funções privadas

Há um debate na comunidade de testes sobre se as funções privadas devem ou não
ser testadas diretamente, e outras linguagens tornam difícil ou impossível
testar funções privadas. Independentemente da filosofia de testes que você
adote, as regras de privacidade do Rust permitem testar funções privadas.
Considere o código da Listagem 11-12 com a função privada `internal_adder`.

<Listing number="11-12" file-name="src/lib.rs" caption="Teste de uma função privada">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-12/src/lib.rs}}
```

</Listing>

Observe que a função `internal_adder` não está marcada como `pub`. Testes são
apenas código Rust, e o módulo `tests` é apenas mais um módulo. Como discutimos
em [“Caminhos para fazer referência a um item na árvore de
módulos”][paths]<!-- ignore -->, itens de módulos filhos podem usar os itens de
seus módulos ancestrais. Nesse teste, trazemos para o escopo todos os itens que
pertencem ao módulo pai de `tests` com `use super::*`, e então o teste pode
chamar `internal_adder`. Se você acha que funções privadas não devem ser
testadas, não há nada no Rust que o obrigue a fazer isso.

### Testes de integração

Em Rust, os testes de integração são inteiramente externos à biblioteca. Eles
usam a biblioteca da mesma maneira que qualquer outro código, o que significa
que só podem chamar funções que fazem parte da API pública da biblioteca. Seu
objetivo é testar se várias partes da biblioteca funcionam corretamente em
conjunto. Unidades de código que funcionam corretamente sozinhas podem
apresentar problemas quando integradas, por isso a cobertura de testes do código
integrado também é importante. Para criar testes de integração, primeiro você
precisa de um diretório _tests_.

#### O diretório _tests_

Criamos um diretório _tests_ no nível superior do diretório do projeto, ao lado
de _src_. O Cargo sabe que deve procurar os arquivos de testes de integração
nesse diretório. Podemos então criar quantos arquivos de teste quisermos, e o
Cargo compilará cada arquivo como um crate individual.

Vamos criar um teste de integração. Com o código da Listagem 11-12 ainda no
arquivo _src/lib.rs_, crie um diretório _tests_ e um novo arquivo chamado
_tests/integration_test.rs_. Sua estrutura de diretórios deve ficar assim:

```text
adder
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    └── integration_test.rs
```

Insira o código da Listagem 11-13 no arquivo _tests/integration_test.rs_.

<Listing number="11-13" file-name="tests/integration_test.rs" caption="Um teste de integração de uma função do crate `adder`">

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-13/tests/integration_test.rs}}
```

</Listing>

Cada arquivo do diretório _tests_ é um crate separado, portanto precisamos
trazer nossa biblioteca para o escopo de cada crate de teste. Por esse motivo,
adicionamos `use
adder::add_two;` no início do código, algo de que não precisávamos nos testes
unitários.

Não precisamos anotar nenhum código de _tests/integration_test.rs_ com
`#[cfg(test)]`. O Cargo trata o diretório _tests_ de forma especial e só compila
os arquivos desse diretório quando executamos `cargo test`. Execute `cargo test`
agora:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-13/output.txt}}
```

As três seções da saída incluem os testes unitários, o teste de integração e os
testes de documentação. Observe que, se algum teste de uma seção falhar, as
seções seguintes não serão executadas. Por exemplo, se um teste unitário falhar,
não haverá saída para os testes de integração e de documentação, porque esses
testes só serão executados se todos os testes unitários passarem.

A primeira seção, dedicada aos testes unitários, é igual à que temos visto. Há
uma linha para cada teste unitário (um chamado `internal` que adicionamos na
Listagem 11-12) e depois uma linha de resumo dos testes unitários.

A seção de testes de integração começa com a linha `Running
tests/integration_test.rs`. Em seguida, há uma linha para cada função de teste
desse teste de integração e uma linha de resumo dos resultados do teste de
integração logo antes do início da seção `Doc-tests adder`.

Cada arquivo de teste de integração tem sua própria seção, portanto, se
adicionarmos mais arquivos ao diretório _tests_, haverá mais seções de testes de
integração.

Ainda podemos executar uma função de teste de integração específica fornecendo o
nome da função de teste como argumento a `cargo test`. Para executar todos os
testes de um arquivo de teste de integração específico, use o argumento `--test`
de `cargo test` seguido do nome do arquivo:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-05-single-integration/output.txt}}
```

Esse comando executa apenas os testes do arquivo _tests/integration_test.rs_.

#### Submódulos em testes de integração

À medida que adicionar mais testes de integração, talvez você queira criar mais
arquivos no diretório _tests_ para ajudar a organizá-los. Por exemplo, você pode
agrupar as funções de teste pela funcionalidade que testam. Como mencionamos
antes, cada arquivo do diretório _tests_ é compilado como um crate separado, o
que é útil para criar escopos distintos que imitem mais de perto a maneira como
os usuários finais usarão seu crate. No entanto, isso significa que os arquivos
do diretório _tests_ não têm o mesmo comportamento dos arquivos de _src_ que
você conheceu no Capítulo 7 ao aprender como separar o código em módulos e
arquivos.

A diferença de comportamento dos arquivos do diretório _tests_ fica mais
evidente quando você tem um conjunto de funções auxiliares para usar em vários
arquivos de testes de integração e tenta seguir os passos da seção [“Separação
de módulos em arquivos distintos”][separating-modules-into-files]<!-- ignore -->
do Capítulo 7 para extraí-las para um módulo comum. Por exemplo, se criarmos
_tests/common.rs_ e colocarmos nele uma função chamada `setup`, poderemos
adicionar a `setup` algum código que queiramos chamar a partir de várias funções
de teste em vários arquivos de teste:

<span class="filename">Nome do arquivo: tests/common.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-12-shared-test-code-problem/tests/common.rs}}
```

Quando executarmos os testes novamente, veremos uma nova seção na saída dos
testes para o arquivo _common.rs_, embora esse arquivo não contenha nenhuma
função de teste e não tenhamos chamado a função `setup` de lugar algum:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-12-shared-test-code-problem/output.txt}}
```

Não queríamos que `common` aparecesse nos resultados dos testes com a indicação
`running 0 tests`. Só queríamos compartilhar um pouco de código com os outros
arquivos de testes de integração. Para evitar que `common` apareça na saída dos
testes, em vez de criar _tests/common.rs_, criaremos _tests/common/mod.rs_. O
diretório do projeto agora fica assim:

```text
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    ├── common
    │   └── mod.rs
    └── integration_test.rs
```

Essa é a convenção de nomenclatura mais antiga que o Rust também entende e que
mencionamos em [“Caminhos de arquivo alternativos”][alt-paths]<!-- ignore --> no
Capítulo 7. Dar esse nome ao arquivo instrui o Rust a não tratar o módulo
`common` como um arquivo de teste de integração. Quando movermos o código da
função `setup` para _tests/common/mod.rs_ e excluirmos o arquivo
_tests/common.rs_, a seção deixará de aparecer na saída dos testes. Os arquivos
em subdiretórios do diretório _tests_ não são compilados como crates separados
nem têm seções na saída dos testes.

Depois de criar _tests/common/mod.rs_, podemos usá-lo como módulo a partir de
qualquer um dos arquivos de testes de integração. Veja um exemplo de chamada à
função `setup` a partir do teste `it_adds_two` em _tests/integration_test.rs_:

<span class="filename">Nome do arquivo: tests/integration_test.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-13-fix-shared-test-code-problem/tests/integration_test.rs}}
```

Observe que a declaração `mod common;` é igual à declaração de módulo que
demonstramos na Listagem 7-21. Então, na função de teste, podemos chamar a
função `common::setup()`.

#### Testes de integração para crates binários

Se nosso projeto for um crate binário que contém apenas um arquivo _src/main.rs_
e não tem um arquivo _src/lib.rs_, não poderemos criar testes de integração no
diretório _tests_ e trazer para o escopo funções definidas no arquivo
_src/main.rs_ com uma instrução `use`. Apenas os crates de biblioteca expõem
funções que outros crates podem usar. Os crates binários são feitos para serem
executados por conta própria.

Esse é um dos motivos pelos quais os projetos Rust que fornecem um binário têm
um arquivo _src/main.rs_ simples que chama a lógica que fica no arquivo
_src/lib.rs_. Usando essa estrutura, os testes de integração _podem_ testar o
crate de biblioteca com `use` para disponibilizar a funcionalidade importante.
Se a funcionalidade importante funcionar, o pouco código que há no arquivo
_src/main.rs_ também funcionará, e essa pequena quantidade de código não precisa
ser testada.

## Resumo

Os recursos de teste do Rust oferecem uma maneira de especificar como o código
deve funcionar para garantir que continue funcionando como você espera, mesmo à
medida que você faz alterações. Os testes unitários exercitam diferentes partes
de uma biblioteca separadamente e podem testar detalhes privados da
implementação. Os testes de integração verificam se várias partes da biblioteca
funcionam corretamente em conjunto e usam a API pública da biblioteca para
testar o código da mesma maneira que o código externo o usará. Embora o sistema
de tipos e as regras de ownership do Rust ajudem a evitar alguns tipos de bugs,
os testes ainda são importantes para reduzir os bugs de lógica relacionados ao
comportamento esperado do código.

Vamos combinar o que você aprendeu neste capítulo e nos anteriores para
trabalhar em um projeto!

[paths]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
[separating-modules-into-files]: ch07-05-separating-modules-into-different-files.html
[alt-paths]: ch07-05-separating-modules-into-different-files.html#alternate-file-paths
