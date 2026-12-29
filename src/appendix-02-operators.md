## Apêndice B: operadores e símbolos

Este apêndice contém um glossário da sintaxe do Rust, incluindo operadores e
outros símbolos que aparecem isoladamente ou no contexto de caminhos, genéricos,
limites de traits, macros, atributos, comentários, tuplas e delimitadores.

### Operadores

A Tabela B-1 contém os operadores do Rust, um exemplo de como cada operador
apareceria em contexto, uma breve explicação e a indicação de se o operador
permite sobrecarga. Se um operador permitir sobrecarga, será indicada a trait a
usar para sobrecarregar esse operador.

<span class="caption">Tabela B-1: Operadores</span>

| Operador                  | Exemplo                                                 | Explicação                                                           | Permite sobrecarga?  |
| ------------------------- | ------------------------------------------------------- | --------------------------------------------------------------------- | -------------- |
| `!`                       | `ident!(...)`, `ident!{...}`, `ident![...]`             | Expansão de macro                                                       |                |
| `!`                       | `!expr`                                                 | Complemento bit a bit ou lógico                                         | `Not`          |
| `!=`                      | `expr != expr`                                          | Comparação de desigualdade                                                | `PartialEq`    |
| `%`                       | `expr % expr`                                           | Resto da divisão                                                  | `Rem`          |
| `%=`                      | `var %= expr`                                           | Resto da divisão e atribuição                                   | `RemAssign`    |
| `&`                       | `&expr`, `&mut expr`                                    | Empréstimo                                                                |                |
| `&`                       | `&type`, `&mut type`, `&'a type`, `&'a mut type`        | Tipo de ponteiro emprestado                                                 |                |
| `&`                       | `expr & expr`                                           | E bit a bit                                                           | `BitAnd`       |
| `&=`                      | `var &= expr`                                           | E bit a bit e atribuição                                            | `BitAndAssign` |
| `&&`                      | `expr && expr`                                          | E lógico com curto-circuito                                          |                |
| `*`                       | `expr * expr`                                           | Multiplicação aritmética                                             | `Mul`          |
| `*=`                      | `var *= expr`                                           | Multiplicação aritmética e atribuição                              | `MulAssign`    |
| `*`                       | `*expr`                                                 | Desreferenciação                                                           | `Deref`        |
| `*`                       | `*const type`, `*mut type`                              | Ponteiro bruto                                                           |                |
| `+`                       | `trait + trait`, `'a + trait`                           | Restrição de tipo composto                                              |                |
| `+`                       | `expr + expr`                                           | Adição aritmética                                                   | `Add`          |
| `+=`                      | `var += expr`                                           | Adição aritmética e atribuição                                    | `AddAssign`    |
| `,`                       | `expr, expr`                                            | Separador de argumentos e elementos                                        |                |
| `-`                       | `- expr`                                                | Negação aritmética                                                   | `Neg`          |
| `-`                       | `expr - expr`                                           | Subtração aritmética                                                | `Sub`          |
| `-=`                      | `var -= expr`                                           | Subtração aritmética e atribuição                                 | `SubAssign`    |
| `->`                      | `fn(...) -> type`, <code>&vert;...&vert; -> type</code> | Tipo de retorno de funções e closures                                      |                |
| `.`                       | `expr.ident`                                            | Acesso a campo                                                          |                |
| `.`                       | `expr.ident(expr, ...)`                                 | Chamada de método                                                           |                |
| `.`                       | `expr.0`, `expr.1` e assim por diante                           | Indexação de tupla                                                        |                |
| `..`                      | `..`, `expr..`, `..expr`, `expr..expr`                  | Literal de intervalo com extremo direito exclusivo                                         | `PartialOrd`   |
| `..=`                     | `..=expr`, `expr..=expr`                                | Literal de intervalo com extremo direito inclusivo                                         | `PartialOrd`   |
| `..`                      | `..expr`                                                | Sintaxe de atualização de literal de struct                                          |                |
| `..`                      | `variant(x, ..)`, `struct_type { x, .. }`               | Vinculação de padrão “e o restante”                                        |                |
| `...`                     | `expr...expr`                                           | (Obsoleto, use `..=` em seu lugar) Em um padrão: padrão de intervalo inclusivo |                |
| `/`                       | `expr / expr`                                           | Divisão aritmética                                                   | `Div`          |
| `/=`                      | `var /= expr`                                           | Divisão aritmética e atribuição                                    | `DivAssign`    |
| `:`                       | `pat: type`, `ident: type`                              | Restrições                                                           |                |
| `:`                       | `ident: expr`                                           | Inicializador de campo de struct                                              |                |
| `:`                       | `'a: loop {...}`                                        | Rótulo de laço                                                            |                |
| `;`                       | `expr;`                                                 | Terminador de instruções e itens                                         |                |
| `;`                       | `[...; len]`                                            | Parte da sintaxe de arrays de tamanho fixo                                       |                |
| `<<`                      | `expr << expr`                                          | Deslocamento à esquerda                                                            | `Shl`          |
| `<<=`                     | `var <<= expr`                                          | Deslocamento à esquerda e atribuição                                             | `ShlAssign`    |
| `<`                       | `expr < expr`                                           | Comparação de menor que                                                  | `PartialOrd`   |
| `<=`                      | `expr <= expr`                                          | Comparação de menor ou igual a                                      | `PartialOrd`   |
| `=`                       | `var = expr`, `ident = type`                            | Atribuição/equivalência                                                |                |
| `==`                      | `expr == expr`                                          | Comparação de igualdade                                                   | `PartialEq`    |
| `=>`                      | `pat => expr`                                           | Parte da sintaxe de um braço de match                                              |                |
| `>`                       | `expr > expr`                                           | Comparação de maior que                                               | `PartialOrd`   |
| `>=`                      | `expr >= expr`                                          | Comparação de maior ou igual a                                   | `PartialOrd`   |
| `>>`                      | `expr >> expr`                                          | Deslocamento à direita                                                           | `Shr`          |
| `>>=`                     | `var >>= expr`                                          | Deslocamento à direita e atribuição                                            | `ShrAssign`    |
| `@`                       | `ident @ pat`                                           | Vinculação de padrão                                                       |                |
| `^`                       | `expr ^ expr`                                           | OU exclusivo bit a bit                                                  | `BitXor`       |
| `^=`                      | `var ^= expr`                                           | OU exclusivo bit a bit e atribuição                                   | `BitXorAssign` |
| <code>&vert;</code>       | <code>pat &vert; pat</code>                             | Alternativas de padrão                                                  |                |
| <code>&vert;</code>       | <code>expr &vert; expr</code>                           | OU bit a bit                                                            | `BitOr`        |
| <code>&vert;=</code>      | <code>var &vert;= expr</code>                           | OU bit a bit e atribuição                                             | `BitOrAssign`  |
| <code>&vert;&vert;</code> | <code>expr &vert;&vert; expr</code>                     | OU lógico com curto-circuito                                           |                |
| `?`                       | `expr?`                                                 | Propagação de erros                                                     |                |

### Símbolos que não são operadores

As tabelas a seguir contêm todos os símbolos que não funcionam como operadores,
ou seja, que não se comportam como uma chamada de função ou método.

A Tabela B-2 mostra símbolos que aparecem isoladamente e são válidos em diversos
lugares.

<span class="caption">Tabela B-2: Sintaxe independente</span>

| Símbolo                                                                 | Explicação                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `'ident`                                                               | Lifetime nomeado ou rótulo de laço                                           |
| Dígitos seguidos imediatamente de `u8`, `i32`, `f64`, `usize` e assim por diante  | Literal numérico de um tipo específico                                       |
| `"..."`                                                                | Literal de string                                                         |
| `r"..."`, `r#"..."#`, `r##"..."##` e assim por diante                          | Literal de string bruta, sem processamento de caracteres de escape                    |
| `b"..."`                                                               | Literal de string de bytes, que constrói um array de bytes em vez de uma string  |
| `br"..."`, `br#"..."#`, `br##"..."##` e assim por diante                       | Literal de string bruta de bytes, combinação de literal de string bruta e de string de bytes    |
| `'...'`                                                                | Literal de caractere                                                      |
| `b'...'`                                                               | Literal de byte ASCII                                                     |
| <code>&vert;...&vert; expr</code>                                      | Closure                                                                |
| `!`                                                                    | Tipo inferior sempre vazio para funções divergentes                       |
| `_`                                                                    | Vinculação de padrão “ignorada”, também usada para facilitar a leitura de literais inteiros |

A Tabela B-3 mostra símbolos que aparecem no contexto de um caminho pela
hierarquia de módulos até um item.

<span class="caption">Tabela B-3: Sintaxe relacionada a caminhos</span>

| Símbolo                                  | Explicação                                                                                                  |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------|
| `ident::ident`                          | Caminho de espaço de nomes                                                                                               |
| `::path`                                | Caminho relativo à raiz do crate (ou seja, um caminho explicitamente absoluto)                                       |
| `self::path`                            | Caminho relativo ao módulo atual (ou seja, um caminho explicitamente relativo)                                   |
| `super::path`                           | Caminho relativo ao módulo pai do módulo atual                                                            |
| `type::ident`, `<type as trait>::ident` | Constantes, funções e tipos associados                                                                   |
| `<type>::...`                           | Item associado a um tipo que não pode ser nomeado diretamente (por exemplo, `<&T>::...`, `<[T]>::...` e assim por diante) |
| `trait::method(...)`                    | Desambiguação de uma chamada de método pela indicação da trait que o define                                             |
| `type::method(...)`                     | Desambiguação de uma chamada de método pela indicação do tipo para o qual está definido                                       |
| `<type as trait>::method(...)`          | Desambiguação de uma chamada de método pela indicação da trait e do tipo                                                    |

A Tabela B-4 mostra símbolos que aparecem no contexto do uso de parâmetros de
tipo genéricos.

<span class="caption">Tabela B-4: Genéricos</span>

| Símbolo                         | Explicação                                                                                                                                         |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `path<...>`                    | Especifica parâmetros de um tipo genérico em um tipo (por exemplo, `Vec<u8>`)                                                                           |
| `path::<...>`, `method::<...>` | Especifica parâmetros de um tipo, função ou método genérico em uma expressão, sintaxe frequentemente chamada de _turbofish_ (por exemplo, `"42".parse::<i32>()`) |
| `fn ident<...> ...`            | Define uma função genérica                                                                                                                             |
| `struct ident<...> ...`        | Define uma estrutura genérica                                                                                                                            |
| `enum ident<...> ...`          | Define uma enumeração genérica                                                                                                                          |
| `impl<...> ...`                | Define uma implementação genérica                                                                                                                       |
| `for<...> type`                | Limites de lifetime de ordem superior                                                                                                                       |
| `type<ident=type>`             | Um tipo genérico em que um ou mais tipos associados têm atribuições específicas (por exemplo, `Iterator<Item=T>`)                                       |

A Tabela B-5 mostra símbolos que aparecem no contexto da imposição de restrições
a parâmetros de tipo genéricos com limites de traits.

<span class="caption">Tabela B-5: Restrições de limites de traits</span>

| Símbolo                        | Explicação                                                                                                                                |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `T: U`                        | Parâmetro genérico `T` restrito a tipos que implementam `U`                                                                              |
| `T: 'a`                       | O tipo genérico `T` deve durar pelo menos tanto quanto o lifetime `'a` (o que significa que o tipo não pode conter, nem mesmo de forma transitiva, referências com lifetimes mais curtos que `'a`) |
| `T: 'static`                  | O tipo genérico `T` não contém referências emprestadas além das que têm lifetime `'static`                                                                 |
| `'b: 'a`                      | O lifetime genérico `'b` deve durar pelo menos tanto quanto o lifetime `'a`                                                                                           |
| `T: ?Sized`                   | Permite que um parâmetro de tipo genérico seja um tipo de tamanho dinâmico                                                                                |
| `'a + trait`, `trait + trait` | Restrição de tipo composto                                                                                                                   |

A Tabela B-6 mostra símbolos que aparecem no contexto da chamada ou definição de
macros e da especificação de atributos em um item.

<span class="caption">Tabela B-6: Macros e atributos</span>

| Símbolo                                      | Explicação        |
| ------------------------------------------- | ------------------ |
| `#[meta]`                                   | Atributo externo    |
| `#![meta]`                                  | Atributo interno    |
| `$ident`                                    | Substituição de macro |
| `$ident:kind`                               | Metavariável de macro |
| `$(...)...`                                 | Repetição de macro   |
| `ident!(...)`, `ident!{...}`, `ident![...]` | Invocação de macro   |

A Tabela B-7 mostra símbolos que criam comentários.

<span class="caption">Tabela B-7: Comentários</span>

| Símbolo     | Explicação             |
| ---------- | ----------------------- |
| `//`       | Comentário de linha            |
| `//!`      | Comentário interno de documentação de linha  |
| `///`      | Comentário externo de documentação de linha  |
| `/*...*/`  | Comentário de bloco           |
| `/*!...*/` | Comentário interno de documentação de bloco |
| `/**...*/` | Comentário externo de documentação de bloco |

A Tabela B-8 mostra os contextos em que se usam parênteses.

<span class="caption">Tabela B-8: Parênteses</span>

| Símbolo                   | Explicação                                                                                 |
| ------------------------ | ------------------------------------------------------------------------------------------- |
| `()`                     | Tupla vazia (também chamada de unidade), tanto o literal quanto o tipo                                               |
| `(expr)`                 | Expressão entre parênteses                                                                    |
| `(expr,)`                | Expressão de tupla de um único elemento                                                             |
| `(type,)`                | Tipo de tupla de um único elemento                                                                   |
| `(expr, ...)`            | Expressão de tupla                                                                            |
| `(type, ...)`            | Tipo de tupla                                                                                  |
| `expr(expr, ...)`        | Expressão de chamada de função, também usada para inicializar `struct`s de tupla e variantes de tupla de um `enum` |

A Tabela B-9 mostra os contextos em que se usam chaves.

<span class="caption">Tabela B-9: Chaves</span>

| Contexto      | Explicação      |
| ------------ | ---------------- |
| `{...}`      | Expressão de bloco |
| `Type {...}` | Literal de struct   |

A Tabela B-10 mostra os contextos em que se usam colchetes.

<span class="caption">Tabela B-10: Colchetes</span>

| Contexto                                            | Explicação                                                                                                                   |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `[...]`                                            | Literal de array                                                                                                                 |
| `[expr; len]`                                      | Literal de array que contém `len` cópias de `expr`                                                                               |
| `[type; len]`                                      | Tipo de array que contém `len` instâncias de `type`                                                                               |
| `expr[expr]`                                       | Indexação de coleção, com suporte a sobrecarga (`Index`, `IndexMut`)                                                                       |
| `expr[..]`, `expr[a..]`, `expr[..b]`, `expr[a..b]` | Indexação de coleção que se apresenta como fatiamento de coleção, usando `Range`, `RangeFrom`, `RangeTo` ou `RangeFull` como “índice” |
