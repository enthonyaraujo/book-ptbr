## Apêndice E: edições

No Capítulo 1, você viu que `cargo new` adiciona alguns metadados sobre uma
edição ao seu arquivo _Cargo.toml_. Este apêndice explica o que isso significa!

A linguagem e o compilador do Rust têm um ciclo de lançamento de seis semanas, o
que significa que os usuários recebem um fluxo constante de novos recursos.
Outras linguagens de programação lançam alterações maiores com menos frequência.
O Rust lança atualizações menores com mais frequência. Depois de algum tempo,
todas essas pequenas mudanças se acumulam. Mas, de um lançamento para o outro,
pode ser difícil olhar para trás e dizer “Nossa, entre o Rust 1.10 e o Rust
1.31, o Rust mudou muito!”.

A cada três anos, aproximadamente, a equipe do Rust produz uma nova _edição_ do
Rust. Cada edição reúne os recursos que foram incorporados em um conjunto bem
definido, com documentação e ferramentas totalmente atualizadas. As novas
edições são distribuídas como parte do processo habitual de lançamento de seis
semanas.

As edições atendem a propósitos diferentes para pessoas diferentes:

- Para usuários ativos do Rust, uma nova edição reúne mudanças incrementais em
  um conjunto fácil de entender.
- Para quem não usa o Rust, uma nova edição sinaliza que foram incorporados
  alguns avanços importantes, o que pode fazer valer a pena dar outra olhada no
  Rust.
- Para quem desenvolve o Rust, uma nova edição oferece um ponto de mobilização
  para o projeto como um todo.

No momento da redação deste texto, estão disponíveis quatro edições do Rust, o
Rust 2015, o Rust 2018, o Rust 2021 e o Rust 2024. Este livro foi escrito usando
as expressões idiomáticas da edição Rust 2024.

A chave `edition` em _Cargo.toml_ indica qual edição o compilador deve usar para
seu código. Se a chave não existir, o Rust usará `2015` como valor da edição por
motivos de compatibilidade com versões anteriores.

Cada projeto pode optar por uma edição diferente da edição padrão de 2015. As
edições podem conter alterações incompatíveis, como a inclusão de uma nova
palavra-chave que entre em conflito com identificadores no código. No entanto, a
menos que você opte por essas alterações, seu código continuará a compilar mesmo
quando você atualizar a versão do compilador do Rust que usa.

Todas as versões do compilador do Rust dão suporte a qualquer edição que
existisse antes do lançamento daquela versão do compilador e podem vincular
entre si crates de quaisquer edições compatíveis. As mudanças de edição afetam
apenas a maneira como o compilador faz a análise sintática inicial do código.
Portanto, se você estiver usando o Rust 2015 e uma de suas dependências usar o
Rust 2018, seu projeto compilará e poderá usar essa dependência. A situação
oposta, em que seu projeto usa o Rust 2018 e uma dependência usa o Rust 2015,
também funciona.

Para deixar claro, a maioria dos recursos estará disponível em todas as edições.
Os desenvolvedores que usarem qualquer edição do Rust continuarão a ver
melhorias à medida que novas versões estáveis forem lançadas. No entanto, em
alguns casos, principalmente quando forem adicionadas novas palavras-chave,
alguns recursos novos talvez só estejam disponíveis em edições posteriores. Você
precisará mudar de edição se quiser aproveitar esses recursos.

Para obter mais detalhes, consulte [_The Rust Edition Guide_][edition-guide].
Trata-se de um livro completo que enumera as diferenças entre as edições e
explica como atualizar automaticamente seu código para uma nova edição por meio
de `cargo fix`.

[edition-guide]: https://doc.rust-lang.org/stable/edition-guide
