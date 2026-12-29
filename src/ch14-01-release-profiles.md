## Personalização de compilações com perfis de lançamento

Em Rust, os _perfis de lançamento_ são perfis predefinidos e personalizáveis com
diferentes configurações que permitem ao programador ter mais controle sobre
várias opções de compilação do código. Cada perfil é configurado
independentemente dos demais.

O Cargo tem dois perfis principais: o perfil `dev`, que o Cargo usa quando você
executa `cargo
build`, e o perfil `release`, que o Cargo usa quando você executa `cargo build
--release`. O perfil `dev` é definido com bons valores padrão para o
desenvolvimento, e o perfil `release` tem bons valores padrão para compilações
de lançamento.

Esses nomes de perfis talvez lhe sejam familiares pela saída de suas
compilações:

<!-- manual-regeneration
anywhere, run:
cargo build
cargo build --release
and ensure output below is accurate
-->

```console
$ cargo build
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.00s
$ cargo build --release
    Finished `release` profile [optimized] target(s) in 0.32s
```

Os nomes `dev` e `release` correspondem a esses diferentes perfis usados pelo
compilador.

O Cargo tem configurações padrão para cada perfil que se aplicam quando você não
adicionou explicitamente nenhuma seção `[profile.*]` ao arquivo _Cargo.toml_ do
projeto. Ao adicionar seções `[profile.*]` para qualquer perfil que queira
personalizar, você pode sobrescrever qualquer subconjunto das configurações
padrão. Por exemplo, estes são os valores padrão da configuração `opt-level`
para os perfis `dev` e `release`:

<span class="filename">Nome do arquivo: Cargo.toml</span>

```toml
[profile.dev]
opt-level = 0

[profile.release]
opt-level = 3
```

A configuração `opt-level` controla a quantidade de otimizações que o Rust
aplicará ao seu código, em uma escala de 0 a 3. Aplicar mais otimizações aumenta
o tempo de compilação, por isso, se estiver em fase de desenvolvimento e
compilando o código com frequência, você vai querer menos otimizações para
compilar mais rápido, mesmo que o código resultante seja executado mais devagar.
O valor padrão de `opt-level` para `dev` é, portanto, `0`. Quando estiver pronto
para lançar o código, é melhor dedicar mais tempo à compilação. Você compilará
em modo de lançamento apenas uma vez, mas executará o programa compilado muitas
vezes, de modo que o modo de lançamento troca um tempo de compilação maior por
um código que é executado mais rápido. É por isso que o valor padrão de
`opt-level` para o perfil `release` é `3`.

Você pode sobrescrever uma configuração padrão adicionando um valor diferente
para ela em _Cargo.toml_. Por exemplo, se quisermos usar o nível de otimização 1
no perfil de desenvolvimento, podemos adicionar estas duas linhas ao arquivo
_Cargo.toml_ do projeto:

<span class="filename">Nome do arquivo: Cargo.toml</span>

```toml
[profile.dev]
opt-level = 1
```

Esse código sobrescreve a configuração padrão de `0`. Agora, quando executarmos
`cargo build`, o Cargo usará os valores padrão do perfil `dev` com a nossa
personalização de `opt-level`. Como definimos `opt-level` como `1`, o Cargo
aplicará mais otimizações do que o padrão, mas não tantas quanto em uma
compilação de lançamento.

Para consultar a lista completa de opções de configuração e valores padrão de
cada perfil, veja [a documentação do
Cargo](https://doc.rust-lang.org/cargo/reference/profiles.html).
