## Apêndice C: traits deriváveis

Em vários pontos do livro, discutimos o atributo `derive`, que você pode aplicar
à definição de uma struct ou de um enum. O atributo `derive` gera código que
implementará uma trait com sua própria implementação padrão no tipo que você
anotou com a sintaxe `derive`.

Neste apêndice, fornecemos uma referência de todas as traits da biblioteca
padrão que você pode usar com `derive`. Cada seção aborda:

- Quais operadores e métodos a derivação dessa trait habilitará
- O que faz a implementação da trait fornecida por `derive`
- O que implementar a trait significa a respeito do tipo
- As condições em que você pode ou não implementar a trait
- Exemplos de operações que exigem a trait

Se quiser um comportamento diferente daquele fornecido pelo atributo `derive`,
consulte a [documentação da biblioteca padrão](../std/index.html)<!-- ignore -->
de cada trait para obter detalhes sobre como implementá-las manualmente.

As traits listadas aqui são as únicas definidas pela biblioteca padrão que podem
ser implementadas em seus tipos usando `derive`. Outras traits definidas na
biblioteca padrão não têm um comportamento padrão razoável, portanto cabe a você
implementá-las da maneira que fizer sentido para o que está tentando realizar.

Um exemplo de trait que não pode ser derivada é `Display`, que trata da
formatação para usuários finais. Você deve sempre considerar a maneira adequada
de exibir um tipo para um usuário final. Que partes do tipo o usuário final deve
poder ver? Que partes ele consideraria relevantes? Qual formato dos dados seria
mais relevante para ele? O compilador do Rust não tem esse discernimento,
portanto não pode fornecer um comportamento padrão adequado para você.

A lista de traits deriváveis fornecida neste apêndice não é exaustiva. As
bibliotecas podem implementar `derive` para suas próprias traits, o que torna a
lista de traits com as quais você pode usar `derive` verdadeiramente aberta a
extensões. Implementar `derive` envolve usar uma macro procedural, o que
abordamos na seção [“Macros `derive`
personalizadas”][custom-derive-macros]<!-- ignore --> do Capítulo 20.

### `Debug` para saída destinada ao programador

A trait `Debug` habilita a formatação de depuração em strings de formatação, que
você indica adicionando `:?` dentro de marcadores de posição `{}`.

A trait `Debug` permite imprimir instâncias de um tipo para fins de depuração,
de modo que você e outros programadores que usam seu tipo possam inspecionar uma
instância em determinado ponto da execução de um programa.

A trait `Debug` é exigida, por exemplo, no uso da macro `assert_eq!`. Essa macro
imprime os valores das instâncias fornecidas como argumentos se a asserção de
igualdade falhar, para que os programadores possam ver por que as duas
instâncias não eram iguais.

### `PartialEq` e `Eq` para comparações de igualdade

A trait `PartialEq` permite comparar instâncias de um tipo para verificar a
igualdade e habilita o uso dos operadores `==` e `!=`.

Derivar `PartialEq` implementa o método `eq`. Quando `PartialEq` é derivada em
structs, duas instâncias são iguais somente se _todos_ os campos forem iguais, e
as instâncias não são iguais se _algum_ campo não for igual. Quando ela é
derivada em enums, cada variante é igual a si mesma e diferente das outras
variantes.

A trait `PartialEq` é exigida, por exemplo, no uso da macro `assert_eq!`, que
precisa poder comparar duas instâncias de um tipo para verificar a igualdade.

A trait `Eq` não tem métodos. Sua finalidade é sinalizar que, para todo valor do
tipo anotado, o valor é igual a si mesmo. A trait `Eq` só pode ser aplicada a
tipos que também implementam `PartialEq`, embora nem todos os tipos que
implementam `PartialEq` possam implementar `Eq`. Um exemplo disso são os tipos
de números de ponto flutuante. A implementação dos números de ponto flutuante
estabelece que duas instâncias do valor que não é um número (`NaN`) não são
iguais entre si.

Um exemplo de situação em que `Eq` é exigida é para chaves em um
`HashMap<K, V>`, para que o `HashMap<K, V>` possa determinar se duas chaves são
iguais.

### `PartialOrd` e `Ord` para comparações de ordem

A trait `PartialOrd` permite comparar instâncias de um tipo para fins de
ordenação. Um tipo que implementa `PartialOrd` pode ser usado com os operadores
`<`, `>`, `<=` e `>=`. Você só pode aplicar a trait `PartialOrd` a tipos que
também implementam `PartialEq`.

Derivar `PartialOrd` implementa o método `partial_cmp`, que retorna um
`Option<Ordering>` que será `None` quando os valores fornecidos não produzirem
uma ordenação. Um exemplo de valor que não produz uma ordenação, embora a
maioria dos valores desse tipo possa ser comparada, é o valor de ponto flutuante
`NaN`. Chamar `partial_cmp` com qualquer número de ponto flutuante e o valor de
ponto flutuante `NaN` retornará `None`.

Quando derivada em structs, `PartialOrd` compara duas instâncias comparando o
valor de cada campo na ordem em que os campos aparecem na definição da struct.
Quando derivada em enums, as variantes do enum declaradas antes na definição do
enum são consideradas menores que as variantes listadas depois.

A trait `PartialOrd` é exigida, por exemplo, para o método `gen_range` do crate
`rand`, que gera um valor aleatório no intervalo especificado por uma expressão
de intervalo.

A trait `Ord` permite saber que, para quaisquer dois valores do tipo anotado,
existirá uma ordenação válida. A trait `Ord` implementa o método `cmp`, que
retorna um `Ordering` em vez de um `Option<Ordering>` porque uma ordenação
válida sempre será possível. Você só pode aplicar a trait `Ord` a tipos que
também implementam `PartialOrd` e `Eq` (e `Eq` exige `PartialEq`). Quando
derivado em structs e enums, `cmp` se comporta da mesma forma que a
implementação derivada de `partial_cmp` com `PartialOrd`.

Um exemplo de situação em que `Ord` é exigida é o armazenamento de valores em um
`BTreeSet<T>`, uma estrutura de dados que armazena os dados com base na ordem de
classificação dos valores.

### `Clone` e `Copy` para duplicar valores

A trait `Clone` permite criar explicitamente uma cópia profunda de um valor, e o
processo de duplicação pode envolver a execução de código arbitrário e a cópia
de dados do heap. Consulte a seção [“Interação de variáveis e dados com
Clone”][variables-and-data-interacting-with-clone]<!-- ignore --> do Capítulo 4
para obter mais informações sobre `Clone`.

Derivar `Clone` implementa o método `clone`, que, quando implementado para o
tipo inteiro, chama `clone` em cada uma das partes do tipo. Isso significa que
todos os campos ou valores do tipo também devem implementar `Clone` para que se
possa derivar `Clone`.

Um exemplo de situação em que `Clone` é exigida é a chamada ao método `to_vec`
em um slice. O slice não é proprietário das instâncias do tipo que ele contém,
mas o vetor retornado por `to_vec` precisará ser proprietário de suas
instâncias, portanto `to_vec` chama `clone` em cada item. Assim, o tipo
armazenado no slice deve implementar `Clone`.

A trait `Copy` permite duplicar um valor copiando apenas os bits armazenados na
pilha, sem necessidade de código arbitrário. Consulte a seção [“Dados
armazenados apenas na pilha: Copy”][stack-only-data-copy]<!-- ignore --> do
Capítulo 4 para obter mais informações sobre `Copy`.

A trait `Copy` não define nenhum método para impedir que os programadores
sobrecarreguem esses métodos e violem a suposição de que nenhum código
arbitrário está sendo executado. Dessa forma, todos os programadores podem
presumir que copiar um valor será muito rápido.

Você pode derivar `Copy` em qualquer tipo cujas partes implementem todas `Copy`.
Um tipo que implementa `Copy` também deve implementar `Clone` porque um tipo que
implementa `Copy` tem uma implementação trivial de `Clone` que realiza a mesma
tarefa que `Copy`.

A trait `Copy` raramente é exigida. Os tipos que implementam `Copy` têm
otimizações disponíveis, o que significa que você não precisa chamar `clone`,
tornando o código mais conciso.

Tudo que é possível com `Copy` você também pode fazer com `Clone`, mas o código
pode ficar mais lento ou ter de usar `clone` em alguns lugares.

### `Hash` para mapear um valor para outro de tamanho fixo

A trait `Hash` permite pegar uma instância de um tipo de tamanho arbitrário e
mapear essa instância para um valor de tamanho fixo usando uma função de hash.
Derivar `Hash` implementa o método `hash`. A implementação derivada do método
`hash` combina o resultado de chamar `hash` em cada uma das partes do tipo, o
que significa que todos os campos ou valores também devem implementar `Hash`
para que se possa derivar `Hash`.

Um exemplo de situação em que `Hash` é exigida é o armazenamento de chaves em um
`HashMap<K, V>` para armazenar dados de forma eficiente.

### `Default` para valores padrão

A trait `Default` permite criar um valor padrão para um tipo. Derivar `Default`
implementa a função `default`. A implementação derivada da função `default`
chama a função `default` em cada parte do tipo, o que significa que todos os
campos ou valores do tipo também devem implementar `Default` para que se possa
derivar `Default`.

A função `Default::default` é comumente usada em combinação com a sintaxe de
atualização de structs discutida na seção [“Criação de instâncias a partir de
outras instâncias com a sintaxe de atualização de
structs”][creating-instances-from-other-instances-with-struct-update-syntax]<!--
ignore --> do Capítulo 5. Você pode personalizar alguns campos de uma struct e
depois definir e usar um valor padrão para os demais campos usando
`..Default::default()`.

A trait `Default` é exigida quando você usa o método `unwrap_or_default` em
instâncias de `Option<T>`, por exemplo. Se o `Option<T>` for `None`, o método
`unwrap_or_default` retornará o resultado de `Default::default` para o tipo `T`
armazenado no `Option<T>`.

[creating-instances-from-other-instances-with-struct-update-syntax]: ch05-01-defining-structs.html#creating-instances-from-other-instances-with-struct-update-syntax
[stack-only-data-copy]: ch04-01-what-is-ownership.html#stack-only-data-copy
[variables-and-data-interacting-with-clone]: ch04-01-what-is-ownership.html#variables-and-data-interacting-with-clone
[custom-derive-macros]: ch20-05-macros.html#custom-derive-macros
