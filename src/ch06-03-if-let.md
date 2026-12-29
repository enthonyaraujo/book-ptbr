## Controle de fluxo conciso com `if let` e `let...else`

A sintaxe `if let` permite combinar `if` e `let` em uma forma mais concisa de
tratar os valores que correspondem a um padrão e ignorar os demais. Considere o
programa da Listagem 6-6, que verifica a correspondência de um valor
`Option<u8>` na variável `config_max`, mas só quer executar código se o valor
for a variante `Some`.

<Listing number="6-6" caption="Um `match` que só se interessa em executar código quando o valor é `Some`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-06/src/main.rs:here}}
```

</Listing>

Se o valor for `Some`, imprimimos o valor contido na variante `Some`
vinculando-o à variável `max` no padrão. Não queremos fazer nada com o valor
`None`. Para satisfazer a expressão `match`, precisamos acrescentar `_ =>
()` depois de processar uma única variante, o que é um trecho de código
repetitivo e incômodo de acrescentar.

Em vez disso, poderíamos escrever isso de forma mais curta usando `if let`. O
código a seguir se comporta da mesma maneira que o `match` da Listagem 6-6:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-12-if-let/src/main.rs:here}}
```

A sintaxe `if let` recebe um padrão e uma expressão separados por um sinal de
igual. Ela funciona da mesma maneira que um `match` em que a expressão é
fornecida ao `match` e o padrão é seu primeiro braço. Neste caso, o padrão é
`Some(max)`, e `max` se vincula ao valor contido em `Some`. Podemos então usar
`max` no corpo do bloco `if let` da mesma maneira que usamos `max` no braço
correspondente do `match`. O código do bloco `if let` só é executado se o valor
corresponder ao padrão.

Usar `if let` significa digitar menos, usar menos recuos e escrever menos código
repetitivo. No entanto, você perde a verificação exaustiva imposta por `match`,
que garante que você não se esqueça de tratar nenhum caso. A escolha entre
`match` e `if
let` depende do que você está fazendo na situação específica e de o ganho de
concisão compensar ou não a perda da verificação exaustiva.

Em outras palavras, você pode pensar em `if let` como açúcar sintático para um
`match` que executa código quando o valor corresponde a um padrão e ignora todos
os demais valores.

Podemos incluir um `else` com um `if let`. O bloco de código associado ao `else`
é o mesmo que estaria associado ao caso `_` na expressão `match` equivalente ao
`if let` com `else`. Lembre-se da definição do enum `Coin` na Listagem 6-4, em
que a variante `Quarter` também continha um valor `UsState`. Se quiséssemos
contar todas as moedas que encontrássemos que não fossem de 25 centavos e também
anunciar o estado das moedas de 25 centavos, poderíamos fazer isso com uma
expressão `match`, assim:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-13-count-and-announce-match/src/main.rs:here}}
```

Ou poderíamos usar uma expressão `if let` com `else`, assim:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-14-count-and-announce-if-let-else/src/main.rs:here}}
```

## Como se manter no “caminho feliz” com `let...else`

Um padrão comum é realizar algum cálculo quando um valor está presente e
retornar um valor padrão caso contrário. Continuando com nosso exemplo das
moedas com um valor `UsState`, se quiséssemos dizer algo engraçado dependendo da
idade do estado representado na moeda de 25 centavos, poderíamos introduzir em
`UsState` um método para verificar a idade de um estado, assim:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-07/src/main.rs:state}}
```

Depois, poderíamos usar `if let` para verificar a correspondência com o tipo de
moeda, introduzindo uma variável `state` no corpo da condição, como na Listagem
6-7.

<Listing number="6-7" caption="Verificação de se um estado existia em 1900 com condicionais aninhadas em um `if let`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-07/src/main.rs:describe}}
```

</Listing>

Isso resolve o problema, mas desloca o trabalho para o corpo da instrução `if
let` e, se o trabalho a fazer for mais complicado, talvez seja difícil
acompanhar exatamente como as ramificações de nível superior se relacionam.
Também poderíamos aproveitar o fato de que as expressões produzem um valor para
obter `state` a partir de `if let` ou retornar antecipadamente, como na Listagem
6-8. (Também seria possível fazer algo semelhante com um `match`.)

<Listing number="6-8" caption="Uso de `if let` para produzir um valor ou retornar antecipadamente">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-08/src/main.rs:describe}}
```

</Listing>

No entanto, essa forma também é um pouco incômoda de acompanhar! Uma ramificação
do `if
let` produz um valor e a outra sai inteiramente da função.

Para facilitar a expressão desse padrão comum, o Rust oferece `let...else`. A
sintaxe `let...else` recebe um padrão à esquerda e uma expressão à direita, de
forma muito semelhante a `if let`, mas não tem uma ramificação `if`, apenas uma
ramificação `else`. Se o padrão corresponder, o valor do padrão será vinculado
no escopo externo. Se o padrão _não_ corresponder, o fluxo do programa seguirá
para o braço `else`, que deve retornar da função.

Na Listagem 6-9, você pode ver como fica a Listagem 6-8 quando usamos
`let...else` no lugar de `if let`.

<Listing number="6-9" caption="Uso de `let...else` para tornar mais claro o fluxo na função">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-09/src/main.rs:describe}}
```

</Listing>

Observe que, dessa maneira, o corpo principal da função permanece no “caminho
feliz”, sem que haja fluxos de controle significativamente diferentes para duas
ramificações, como ocorria com `if let`.

Se você se deparar com uma situação em que a lógica do programa ficaria muito
extensa se expressa com um `match`, lembre-se de que `if let` e `let...else`
também fazem parte da sua caixa de ferramentas do Rust.

## Resumo

Agora já vimos como usar enums para criar tipos personalizados que podem assumir
um dentre um conjunto de valores enumerados. Mostramos como o tipo `Option<T>`
da biblioteca padrão ajuda você a usar o sistema de tipos para evitar erros.
Quando os valores de um enum contêm dados, você pode usar `match` ou `if let`
para extrair e usar esses valores, dependendo de quantos casos precisa tratar.

Agora seus programas Rust podem expressar conceitos do seu domínio usando
structs e enums. Criar tipos personalizados para usar na API garante a segurança
de tipos: o compilador assegurará que suas funções recebam apenas valores do
tipo que cada uma espera.

Para oferecer aos usuários uma API bem organizada, fácil de usar e que exponha
exatamente o que eles precisarão, vamos agora conhecer os módulos do Rust.
