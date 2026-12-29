## Refutabilidade: a possibilidade de um padrão não corresponder

Os padrões têm duas formas, refutáveis e irrefutáveis. Padrões que correspondem
a qualquer valor possível que seja passado são _irrefutáveis_. Um exemplo seria
`x` na instrução `let x = 5;`, pois `x` corresponde a qualquer coisa e,
portanto, a correspondência não pode falhar. Padrões que podem não corresponder
a algum valor possível são _refutáveis_. Um exemplo seria `Some(x)` na expressão
`if let Some(x) =
a_value`, pois, se o valor na variável `a_value` for `None` em vez de `Some`, o
padrão `Some(x)` não corresponderá.

Parâmetros de função, instruções `let` e laços `for` só podem aceitar padrões
irrefutáveis porque o programa não pode fazer nada de significativo quando os
valores não correspondem. As expressões `if let` e `while let` e a instrução
`let...else` aceitam padrões refutáveis e irrefutáveis, mas o compilador emite
um aviso contra o uso de padrões irrefutáveis porque, por definição, essas
construções se destinam a lidar com uma possível falha. A funcionalidade de uma
condicional está em sua capacidade de agir de forma diferente dependendo do
sucesso ou da falha.

Em geral, você não deve precisar se preocupar com a distinção entre padrões
refutáveis e irrefutáveis. No entanto, precisa conhecer o conceito de
refutabilidade para saber como agir quando o vir em uma mensagem de erro. Nesses
casos, precisará mudar o padrão ou a construção com a qual o está usando,
dependendo do comportamento pretendido do código.

Vamos ver um exemplo do que acontece quando tentamos usar um padrão refutável
onde o Rust exige um padrão irrefutável e vice-versa. A Listagem 19-8 mostra uma
instrução `let`, mas, para o padrão, especificamos `Some(x)`, um padrão
refutável. Como você deve imaginar, esse código não compilará.

<Listing number="19-8" caption="Tentativa de usar um padrão refutável com `let`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-08/src/main.rs:here}}
```

</Listing>

Se `some_option_value` fosse um valor `None`, ele não corresponderia ao padrão
`Some(x)`, o que significa que o padrão é refutável. No entanto, a instrução
`let` só pode aceitar um padrão irrefutável porque não há nada válido que o
código possa fazer com um valor `None`. Em tempo de compilação, o Rust reclamará
que tentamos usar um padrão refutável onde se exige um padrão irrefutável:

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-08/output.txt}}
```

Como não cobrimos (e nem poderíamos cobrir!) todos os valores válidos com o
padrão `Some(x)`, o Rust produz, com razão, um erro do compilador.

Se tivermos um padrão refutável onde é necessário um padrão irrefutável, podemos
corrigir isso alterando o código que usa o padrão. Em vez de usar `let`, podemos
usar `let...else`. Assim, se o padrão não corresponder, o código entre chaves
tratará o valor. A Listagem 19-9 mostra como corrigir o código da Listagem 19-8.

<Listing number="19-9" caption="Uso de `let...else` e de um bloco com padrões refutáveis em vez de `let`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-09/src/main.rs:here}}
```

</Listing>

Demos uma saída ao código! Esse código é perfeitamente válido, embora isso
signifique que não podemos usar um padrão irrefutável sem receber um aviso. Se
fornecermos a `let...else` um padrão que sempre corresponderá, como `x`,
conforme mostra a Listagem 19-10, o compilador emitirá um aviso.

<Listing number="19-10" caption="Tentativa de usar um padrão irrefutável com `let...else`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-10/src/main.rs:here}}
```

</Listing>

O Rust reclama que não faz sentido usar `let...else` com um padrão irrefutável
porque o `else` nunca será alcançado:

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-10/output.txt}}
```

Por esse motivo, os braços de correspondência devem usar padrões refutáveis,
exceto o último braço, que deve corresponder a quaisquer valores restantes com
um padrão irrefutável. O Rust permite usar um padrão irrefutável em um `match`
com um único braço, mas essa sintaxe não é particularmente útil e poderia ser
substituída por uma instrução `let` mais simples.

Agora que você sabe onde usar padrões e qual é a diferença entre padrões
refutáveis e irrefutáveis, vamos abordar toda a sintaxe que podemos usar para
criar padrões.
