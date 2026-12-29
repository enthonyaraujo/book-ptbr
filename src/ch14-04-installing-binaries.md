<!-- Old headings. Do not remove or links may break. -->

<a id="installing-binaries-from-cratesio-with-cargo-install"></a>

## Instalação de binários com `cargo install`

O comando `cargo install` permite instalar e usar crates binários localmente.
Sua finalidade não é substituir os pacotes do sistema, mas oferecer uma forma
conveniente de os desenvolvedores Rust instalarem ferramentas que outras pessoas
compartilharam no [crates.io](https://crates.io/)<!-- ignore -->. Observe que
você só pode instalar pacotes que tenham alvos binários. Um _alvo binário_ é o
programa executável criado se o crate tiver um arquivo _src/main.rs_ ou outro
arquivo especificado como binário, ao contrário de um alvo de biblioteca, que
não é executável por conta própria, mas é adequado para inclusão em outros
programas. Geralmente, os crates têm informações no arquivo README sobre se o
crate é uma biblioteca, tem um alvo binário ou ambos.

Todos os binários instalados com `cargo install` são armazenados na pasta _bin_
da raiz da instalação. Se você instalou o Rust usando _rustup.rs_ e não tem
configurações personalizadas, esse diretório será *$HOME/.cargo/bin*.
Certifique-se de que esse diretório esteja no seu `$PATH` para poder executar os
programas que instalou com `cargo install`.

Por exemplo, no Capítulo 12, mencionamos que há uma implementação em Rust da
ferramenta `grep` chamada `ripgrep` para fazer buscas em arquivos. Para instalar
`ripgrep`, podemos executar o seguinte:

<!-- manual-regeneration
cargo install something you don't have, copy relevant output below
-->

```console
$ cargo install ripgrep
    Updating crates.io index
  Downloaded ripgrep v14.1.1
  Downloaded 1 crate (213.6 KB) in 0.40s
  Installing ripgrep v14.1.1
--snip--
   Compiling grep v0.3.2
    Finished `release` profile [optimized + debuginfo] target(s) in 6.73s
  Installing ~/.cargo/bin/rg
   Installed package `ripgrep v14.1.1` (executable `rg`)
```

A penúltima linha da saída mostra o local e o nome do binário instalado, que no
caso de `ripgrep` é `rg`. Desde que o diretório de instalação esteja no seu
`$PATH`, como mencionado anteriormente, você pode então executar `rg --help` e
começar a usar uma ferramenta mais rápida e mais ao estilo do Rust para fazer
buscas em arquivos!
