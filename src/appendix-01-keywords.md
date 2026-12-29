## Apêndice A: palavras-chave

As listas a seguir contêm palavras-chave reservadas para uso atual ou futuro
pela linguagem Rust. Como tal, elas não podem ser usadas como identificadores
(exceto como identificadores brutos, como discutimos na seção [“Identificadores
brutos”][raw-identifiers]<!-- ignore -->). _Identificadores_ são nomes de
funções, variáveis, parâmetros, campos de structs, módulos, crates, constantes,
macros, valores estáticos, atributos, tipos, traits ou lifetimes.

[raw-identifiers]: #raw-identifiers

### Palavras-chave em uso

A seguir, apresentamos uma lista das palavras-chave atualmente em uso, com a
descrição de suas funcionalidades.

- **`as`**: Realizar conversões primitivas, eliminar a ambiguidade quanto à
  trait específica que contém um item ou renomear itens em instruções `use`.
- **`async`**: Retornar um `Future` em vez de bloquear a thread atual.
- **`await`**: Suspender a execução até que o resultado de um `Future` esteja
  pronto.
- **`break`**: Sair de um laço imediatamente.
- **`const`**: Definir itens constantes ou ponteiros brutos constantes.
- **`continue`**: Prosseguir para a próxima iteração do laço.
- **`crate`**: Em um caminho de módulo, refere-se à raiz do crate.
- **`dyn`**: Despacho dinâmico para um objeto de trait.
- **`else`**: Alternativa para as construções de fluxo de controle `if` e
  `if let`.
- **`enum`**: Definir uma enumeração.
- **`extern`**: Vincular uma função ou variável externa.
- **`false`**: Literal booleano falso.
- **`fn`**: Definir uma função ou o tipo ponteiro de função.
- **`for`**: Percorrer itens de um iterador em um laço, implementar uma trait ou
  especificar um lifetime de ordem superior.
- **`if`**: Ramificar o fluxo com base no resultado de uma expressão
  condicional.
- **`impl`**: Implementar funcionalidade inerente ou de uma trait.
- **`in`**: Parte da sintaxe do laço `for`.
- **`let`**: Vincular uma variável.
- **`loop`**: Executar um laço incondicionalmente.
- **`match`**: Verificar a correspondência de um valor com padrões.
- **`mod`**: Definir um módulo.
- **`move`**: Fazer uma closure assumir o ownership de tudo que captura.
- **`mut`**: Indicar mutabilidade em referências, ponteiros brutos ou vínculos
  de padrões.
- **`pub`**: Indicar visibilidade pública em campos de structs, blocos `impl` ou
  módulos.
- **`ref`**: Vincular por referência.
- **`return`**: Retornar de uma função.
- **`Self`**: Um alias de tipo para o tipo que estamos definindo ou
  implementando.
- **`self`**: Sujeito do método ou módulo atual.
- **`static`**: Variável global ou lifetime que dura toda a execução do
  programa.
- **`struct`**: Definir uma estrutura.
- **`super`**: Módulo pai do módulo atual.
- **`trait`**: Definir uma trait.
- **`true`**: Literal booleano verdadeiro.
- **`type`**: Definir um alias de tipo ou um tipo associado.
- **`union`**: Definir uma [união][union]<!-- ignore -->. Só é uma palavra-chave
  quando usada em uma declaração de união.
- **`unsafe`**: Indicar código, funções, traits ou implementações inseguros.
- **`use`**: Trazer símbolos para o escopo.
- **`where`**: Indicar cláusulas que restringem um tipo.
- **`while`**: Executar um laço condicionalmente com base no resultado de uma
  expressão.

[union]: ../reference/items/unions.html

### Palavras-chave reservadas para uso futuro

As palavras-chave a seguir ainda não têm nenhuma funcionalidade, mas são
reservadas pelo Rust para possível uso futuro:

- `abstract`
- `become`
- `box`
- `do`
- `final`
- `gen`
- `macro`
- `override`
- `priv`
- `try`
- `typeof`
- `unsized`
- `virtual`
- `yield`

### Raw Identifiers

Os _identificadores brutos_ são a sintaxe que permite usar palavras-chave onde
normalmente não seriam permitidas. Você usa um identificador bruto prefixando
uma palavra-chave com `r#`.

Por exemplo, `match` é uma palavra-chave. Se você tentar compilar a função a
seguir, que usa `match` como nome:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust,ignore,does_not_compile
fn match(needle: &str, haystack: &str) -> bool {
    haystack.contains(needle)
}
```

obterá este erro:

```text
error: expected identifier, found keyword `match`
 --> src/main.rs:4:4
  |
4 | fn match(needle: &str, haystack: &str) -> bool {
  |    ^^^^^ expected identifier, found keyword
```

O erro mostra que você não pode usar a palavra-chave `match` como identificador
da função. Para usar `match` como nome de função, você precisa usar a sintaxe de
identificador bruto, assim:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
fn r#match(needle: &str, haystack: &str) -> bool {
    haystack.contains(needle)
}

fn main() {
    assert!(r#match("foo", "foobar"));
}
```

Esse código compilará sem erros. Observe o prefixo `r#` no nome da função tanto
em sua definição quanto no ponto em que a função é chamada em `main`.

Os identificadores brutos permitem que você use qualquer palavra que escolher
como identificador, mesmo que essa palavra seja uma palavra-chave reservada.
Isso nos dá mais liberdade para escolher nomes de identificadores e também nos
permite fazer a integração com programas escritos em uma linguagem em que essas
palavras não sejam palavras-chave. Além disso, os identificadores brutos
permitem usar bibliotecas escritas em uma edição do Rust diferente da que seu
crate usa. Por exemplo, `try` não é uma palavra-chave na edição de 2015, mas é
nas edições de 2018, 2021 e 2024. Se você depender de uma biblioteca que foi
escrita usando a edição de 2015 e tem uma função `try`, precisará usar a sintaxe
de identificador bruto, `r#try` neste caso, para chamar essa função a partir de
seu código em edições posteriores. Consulte o [Apêndice
E][appendix-e]<!-- ignore --> para obter mais informações sobre as edições.

[appendix-e]: appendix-05-editions.html
