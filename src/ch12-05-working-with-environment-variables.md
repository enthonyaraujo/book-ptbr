## Como trabalhar com variáveis de ambiente

Vamos melhorar o binário `minigrep` adicionando uma nova funcionalidade: uma
opção de busca que não diferencie maiúsculas de minúsculas que o usuário pode
ativar por meio de uma variável de ambiente. Podemos tornar essa funcionalidade
uma opção de linha de comando e exigir que os usuários a especifiquem cada vez
que quiserem que ela seja aplicada, mas, ao torná-la uma variável de ambiente,
permitimos que os usuários definam a variável de ambiente apenas uma vez e façam
todas as suas buscas sem distinguir maiúsculas de minúsculas naquela sessão de
terminal.

<!-- Old headings. Do not remove or links may break. -->
<a id="writing-a-failing-test-for-the-case-insensitive-search-function"></a>

### Escrita de um teste que falha para a busca sem distinção entre maiúsculas e minúsculas

Primeiro, adicionamos uma nova função `search_case_insensitive` à biblioteca
`minigrep` que será chamada quando a variável de ambiente tiver um valor.
Continuaremos seguindo o processo de TDD, então o primeiro passo é novamente
escrever um teste que falhe. Vamos adicionar um novo teste para a nova função
`search_case_insensitive` e renomear nosso teste antigo de `one_result` para
`case_sensitive` para esclarecer as diferenças entre os dois testes, como
mostrado na Listagem 12-20.

<Listing number="12-20" file-name="src/lib.rs" caption="Adição de um novo teste que falha para a função que estamos prestes a adicionar e que não distingue maiúsculas de minúsculas">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-20/src/lib.rs:here}}
```

</Listing>

Note que editamos também o `contents` do teste antigo. Adicionamos uma nova
linha com o texto `"Duct tape."`, usando um _D_ maiúsculo que não deveria
corresponder à consulta `"duct"` quando realizamos a busca distinguindo
maiúsculas de minúsculas. Alterar o teste antigo dessa forma ajuda a garantir
que não quebremos acidentalmente a funcionalidade de busca que distingue
maiúsculas de minúsculas e que já implementamos. Esse teste deve passar agora e
deve continuar passando enquanto trabalhamos na busca que não distingue
maiúsculas de minúsculas.

O novo teste da busca que _não distingue_ maiúsculas de minúsculas usa `"rUsT"`
como consulta. Na função `search_case_insensitive` que estamos prestes a
adicionar, a consulta `"rUsT"` deve corresponder à linha que contém `"Rust:"`
com um _R_ maiúsculo e à linha `"Trust me."`, embora ambas usem maiúsculas e
minúsculas de forma diferente da consulta. Esse é o nosso teste que falha, e ele
não compilará porque ainda não definimos a função `search_case_insensitive`.
Fique à vontade para adicionar um esboço de implementação que sempre retorne um
vetor vazio, de maneira semelhante ao que fizemos com a função `search` na
Listagem 12-16, para ver o teste compilar e falhar.

### Implementação da função `search_case_insensitive`

A função `search_case_insensitive`, mostrada na Listagem 12-21, será quase
idêntica à função `search`. A única diferença é que converteremos `query` e cada
`line` para minúsculas para que, independentemente do uso de maiúsculas ou
minúsculas nos argumentos de entrada, ambos estejam em minúsculas quando
verificarmos se a linha contém a consulta.

<Listing number="12-21" file-name="src/lib.rs" caption="Conversão da consulta e da linha para minúsculas na definição de `search_case_insensitive` antes de compará-las">

```rust,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-21/src/lib.rs:here}}
```

</Listing>

Primeiro, convertemos a string `query` para minúsculas e a armazenamos em uma
nova variável com o mesmo nome, sombreando a `query` original. Chamar
`to_lowercase` na consulta é necessário para que, seja a consulta do usuário
`"rust"`, `"RUST"`, `"Rust"` ou `"rUsT"`, tratemos a consulta como se fosse
`"rust"`, sem distinguir maiúsculas de minúsculas. Embora `to_lowercase` dê
conta dos casos básicos de Unicode, não terá 100 por cento de precisão. Se
estivéssemos escrevendo uma aplicação real, iríamos querer trabalhar um pouco
mais nisso, mas esta seção trata de variáveis de ambiente, não de Unicode, então
vamos parar por aqui.

Note que `query` agora é uma `String` e não um slice de string porque chamar
`to_lowercase` cria novos dados em vez de referenciar dados existentes. Digamos
que a consulta é `"rUsT"`, por exemplo: esse slice de string não contém as
letras `u` ou `t` minúsculas para usarmos, então precisamos alocar uma nova
`String` contendo `"rust"`. Quando passamos `query` como argumento para o método
`contains` agora, precisamos adicionar um e comercial porque a assinatura do
`contains` é definida para receber um slice de string.

Em seguida, adicionamos uma chamada para `to_lowercase` em cada `line` para
tornar todos os caracteres minúsculos. Agora que convertemos `line` e `query`
para minúsculas, encontraremos correspondências independentemente do uso de
maiúsculas e minúsculas na consulta.

Vamos ver se esta implementação passa nos testes:

```console
{{#include ../listings/ch12-an-io-project/listing-12-21/output.txt}}
```

Ótimo! Eles passaram. Agora vamos chamar a nova função `search_case_insensitive`
a partir da função `run`. Primeiro, vamos adicionar uma opção de configuração à
struct `Config` para alternar entre distinguir ou não maiúsculas de minúsculas
na busca. Adicionar este campo causará erros do compilador porque ainda não
inicializamos este campo em nenhum lugar:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-22/src/main.rs:here}}
```

Adicionamos o campo `ignore_case` que armazena um valor booleano. Em seguida, a
função `run` precisa verificar o valor do campo `ignore_case` e usar esse valor
para decidir se chamará a função `search` ou a função `search_case_insensitive`,
como mostrado na Listagem 12-22. Isso ainda não compilará.

<Listing number="12-22" file-name="src/main.rs" caption="Chamada a `search` ou a `search_case_insensitive` com base no valor de `config.ignore_case`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-22/src/main.rs:there}}
```

</Listing>

Finalmente, precisamos verificar a variável de ambiente. As funções para
trabalhar com variáveis de ambiente estão no módulo `env` da biblioteca padrão,
que já está no escopo no início de _src/main.rs_. Vamos usar a função `var` do
módulo `env` para verificar se foi definido algum valor para a variável de
ambiente chamada `IGNORE_CASE`, como mostrado na Listagem 12-23.

<Listing number="12-23" file-name="src/main.rs" caption="Verificação da existência de algum valor na variável de ambiente chamada `IGNORE_CASE`">

```rust,ignore,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-23/src/main.rs:here}}
```

</Listing>

Aqui, criamos uma nova variável, `ignore_case`. Para definir seu valor, chamamos
a função `env::var` e passamos o nome da variável de ambiente `IGNORE_CASE`. A
função `env::var` retorna um `Result` que será a variante `Ok` bem-sucedida que
contém o valor da variável de ambiente se essa variável estiver definida para
qualquer valor. Ela retornará a variante `Err` se a variável de ambiente não
estiver definida.

Estamos usando o método `is_ok` no `Result` para verificar se a variável de
ambiente está definida, o que significa que o programa deve realizar uma busca
que não diferencie maiúsculas de minúsculas. Se a variável de ambiente
`IGNORE_CASE` não estiver definida, `is_ok` retornará `false` e o programa
realizará uma busca que diferencie maiúsculas de minúsculas. Não importa o
_valor_ da variável de ambiente, apenas se ela está definida ou não, por isso
estamos verificando `is_ok` em vez de usar `unwrap`, `expect` ou qualquer um dos
outros métodos que já vimos no `Result`.

Passamos o valor da variável `ignore_case` para a instância `Config` para que a
função `run` possa ler esse valor e decidir se chama `search_case_insensitive`
ou `search`, como implementamos na Listagem 12-22.

Vamos tentar! Primeiro, vamos executar nosso programa sem a variável de ambiente
definida e com a consulta `to`, que deve corresponder a qualquer linha que
contenha a palavra _to_ em minúsculas:

```console
{{#include ../listings/ch12-an-io-project/listing-12-23/output.txt}}
```

Parece que isso ainda funciona! Agora vamos executar o programa com
`IGNORE_CASE` definido como `1`, mas com a mesma consulta `to`:

```console
$ IGNORE_CASE=1 cargo run -- to poem.txt
```

Se você estiver usando o PowerShell, precisará definir a variável de ambiente e
executar o programa como comandos separados:

```console
PS> $Env:IGNORE_CASE=1; cargo run -- to poem.txt
```

Isso fará com que `IGNORE_CASE` persista pelo resto da sua sessão de shell. Você
pode remover essa variável com o cmdlet `Remove-Item`:

```console
PS> Remove-Item Env:IGNORE_CASE
```

Devemos obter linhas que contenham _to_, possivelmente com letras maiúsculas:

<!-- manual-regeneration
cd listings/ch12-an-io-project/listing-12-23
IGNORE_CASE=1 cargo run -- to poem.txt
can't extract because of the environment variable
-->

```console
Are you nobody, too?
How dreary to be somebody!
To tell your name the livelong day
To an admiring bog!
```

Excelente, também obtivemos linhas contendo _To_! O programa `minigrep` agora
pode realizar uma busca sem distinção entre maiúsculas e minúsculas, controlada
por uma variável de ambiente. Agora você sabe como gerenciar opções definidas
tanto por argumentos da linha de comando quanto por variáveis de ambiente.

Alguns programas permitem argumentos _e_ variáveis de ambiente para a mesma
configuração. Nesses casos, os programas determinam que um ou outro tem
precedência. Como mais um exercício para fazer por conta própria, tente
controlar a distinção entre maiúsculas e minúsculas por meio de um argumento de
linha de comando ou de uma variável de ambiente. Decida se o argumento de linha
de comando ou a variável de ambiente deve ter precedência se o programa for
executado com um deles configurado para distinguir maiúsculas de minúsculas e o
outro para ignorar essa diferença.

O módulo `std::env` contém muitas outras funcionalidades úteis para lidar com
variáveis de ambiente: consulte sua documentação para ver o que está disponível.
