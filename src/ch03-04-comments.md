## Comentários

Todos os programadores se esforçam para tornar o código fácil de entender, mas
às vezes é preciso dar uma explicação adicional. Nesses casos, os programadores
deixam no código-fonte _comentários_ que o compilador ignora, mas que podem ser
úteis para quem lê o código-fonte.

Veja um comentário simples:

```rust
// hello, world
```

Em Rust, o estilo idiomático de comentários começa com duas barras, e o
comentário se estende até o fim da linha. Para comentários que ocupam mais de
uma linha, é preciso incluir `//` em cada linha, assim:

```rust
// So we're doing something complicated here, long enough that we need
// multiple lines of comments to do it! Whew! Hopefully, this comment will
// explain what's going on.
```

Os comentários também podem ficar no final de linhas que contêm código:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-24-comments-end-of-line/src/main.rs}}
```

Mas é mais comum vê-los usados neste formato, com o comentário em uma linha
separada acima do código a que se refere:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-25-comments-above-line/src/main.rs}}
```

O Rust também tem outro tipo de comentário, os comentários de documentação, que
discutiremos na seção [“Publicação de um crate no
Crates.io”][publishing]<!-- ignore --> do Capítulo 14.

[publishing]: ch14-02-publishing-to-crates-io.html
