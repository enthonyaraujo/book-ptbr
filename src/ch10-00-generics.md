# Tipos genéricos, traits e lifetimes

Toda linguagem de programação tem ferramentas para lidar de maneira eficaz com a
duplicação de conceitos. Em Rust, uma dessas ferramentas são os _genéricos_, que
representam de forma abstrata tipos concretos ou outras propriedades. Podemos
expressar o comportamento dos genéricos ou como se relacionam com outros
genéricos sem saber o que ocupará seu lugar na compilação e na execução do
código.

Funções podem receber parâmetros de algum tipo genérico, em vez de um tipo
concreto como `i32` ou `String`, da mesma forma que recebem parâmetros com
valores desconhecidos para executar o mesmo código com vários valores concretos.
Na verdade, já usamos genéricos no Capítulo 6 com `Option<T>`, no Capítulo 8 com
`Vec<T>` e `HashMap<K, V>` e no Capítulo 9 com `Result<T, E>`. Neste capítulo,
você explorará como definir seus próprios tipos, funções e métodos com
genéricos!

Primeiro, vamos rever como extrair uma função para reduzir a duplicação de
código. Em seguida, usaremos a mesma técnica para criar uma função genérica a
partir de duas funções que diferem apenas nos tipos dos parâmetros. Também
explicaremos como usar tipos genéricos nas definições de structs e enums.

Depois, você aprenderá a usar traits para definir comportamentos de forma
genérica. Você pode combinar traits com tipos genéricos para restringir um tipo
genérico de modo que aceite apenas tipos que tenham um comportamento específico,
em vez de aceitar qualquer tipo.

Por fim, discutiremos os _lifetimes_, uma variedade de genéricos que fornece ao
compilador informações sobre como as referências se relacionam entre si. Os
lifetimes nos permitem dar ao compilador informações suficientes sobre valores
emprestados para que ele possa garantir a validade das referências em mais
situações do que conseguiria sem nossa ajuda.

## Eliminação de duplicação por meio da extração de uma função

Os genéricos permitem substituir tipos específicos por um parâmetro que
representa vários tipos para eliminar a duplicação de código. Antes de nos
aprofundarmos na sintaxe dos genéricos, vamos primeiro ver como eliminar a
duplicação sem envolver tipos genéricos, extraindo uma função que substitui
valores específicos por um parâmetro que representa vários valores. Em seguida,
aplicaremos a mesma técnica para extrair uma função genérica! Ao aprender a
reconhecer código duplicado que pode extrair para uma função, você começará a
reconhecer código duplicado que pode usar genéricos.

Começaremos com o pequeno programa da Listagem 10-1, que encontra o maior número
de uma lista.

<Listing number="10-1" file-name="src/main.rs" caption="Localização do maior número em uma lista de números">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-01/src/main.rs:here}}
```

</Listing>

Armazenamos uma lista de inteiros na variável `number_list` e colocamos uma
referência ao primeiro número da lista em uma variável chamada `largest`. Em
seguida, iteramos sobre todos os números da lista e, se o número atual for maior
que o número armazenado em `largest`, substituímos a referência nessa variável.
No entanto, se o número atual for menor ou igual ao maior número visto até
agora, a variável não muda e o código passa ao próximo número da lista. Depois
de considerarmos todos os números da lista, `largest` deve fazer referência ao
maior número, que nesse caso é 100.

Agora recebemos a tarefa de encontrar o maior número em duas listas diferentes
de números. Para isso, podemos optar por duplicar o código da Listagem 10-1 e
usar a mesma lógica em dois lugares diferentes do programa, como mostra a
Listagem 10-2.

<Listing number="10-2" file-name="src/main.rs" caption="Código para encontrar o maior número em *duas* listas de números">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-02/src/main.rs}}
```

</Listing>

Embora esse código funcione, duplicar código é tedioso e propenso a erros.
Também precisamos nos lembrar de atualizar o código em vários lugares quando
quisermos alterá-lo.

Para eliminar essa duplicação, criaremos uma abstração definindo uma função que
opere sobre qualquer lista de inteiros passada como parâmetro. Essa solução
torna nosso código mais claro e nos permite expressar de forma abstrata o
conceito de encontrar o maior número de uma lista.

Na Listagem 10-3, extraímos o código que encontra o maior número para uma função
chamada `largest`. Em seguida, chamamos a função para encontrar o maior número
nas duas listas da Listagem 10-2. Também poderíamos usar a função em qualquer
outra lista de valores `i32` que viéssemos a ter no futuro.

<Listing number="10-3" file-name="src/main.rs" caption="Código abstraído para encontrar o maior número em duas listas">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-03/src/main.rs:here}}
```

</Listing>

A função `largest` tem um parâmetro chamado `list`, que representa qualquer
slice concreto de valores `i32` que possamos passar à função. Assim, quando
chamamos a função, o código opera sobre os valores específicos que passamos.

Em resumo, estes foram os passos que seguimos para passar do código da Listagem
10-2 ao da Listagem 10-3:

1. Identificar o código duplicado.
1. Extrair o código duplicado para o corpo da função e especificar as entradas e
   os valores de retorno desse código na assinatura da função.
1. Atualizar as duas ocorrências do código duplicado para que chamem a função em
   seu lugar.

A seguir, usaremos esses mesmos passos com genéricos para reduzir a duplicação
de código. Da mesma forma que o corpo da função pode operar sobre uma `list`
abstrata em vez de valores específicos, os genéricos permitem que o código opere
sobre tipos abstratos.

Por exemplo, digamos que tivéssemos duas funções, uma que encontra o maior item
em um slice de valores `i32` e outra que encontra o maior item em um slice de
valores `char`. Como eliminaríamos essa duplicação? Vamos descobrir!
