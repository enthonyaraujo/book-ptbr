## Extensão do Cargo com comandos personalizados

O Cargo foi projetado para que você possa estendê-lo com novos subcomandos sem
precisar modificá-lo. Se um binário no seu `$PATH` se chamar `cargo-something`,
você poderá executá-lo como se fosse um subcomando do Cargo executando
`cargo something`. Comandos personalizados como esse também são listados quando
você executa `cargo --list`. Poder usar `cargo install` para instalar extensões
e depois executá-las da mesma forma que as ferramentas nativas do Cargo é uma
vantagem muito prática do projeto do Cargo!

## Resumo

Compartilhar código com o Cargo e o
[crates.io](https://crates.io/)<!-- ignore --> é parte do que torna o
ecossistema Rust útil para muitas tarefas diferentes. A biblioteca padrão do
Rust é pequena e estável, mas é fácil compartilhar, usar e melhorar crates em um
ritmo diferente do da linguagem. Não tenha receio de compartilhar no
[crates.io](https://crates.io/)<!-- ignore
--> o código que é útil para você. É provável que ele também seja útil para
outra pessoa!
