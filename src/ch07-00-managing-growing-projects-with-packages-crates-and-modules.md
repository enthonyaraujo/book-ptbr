<!-- Old headings. Do not remove or links may break. -->

<a id="managing-growing-projects-with-packages-crates-and-modules"></a>

# Pacotes, crates e módulos

À medida que você escrever programas maiores, organizar o código será cada vez
mais importante. Ao agrupar funcionalidades relacionadas e separar o código de
recursos distintos, você deixará claro onde encontrar o código que implementa
determinado recurso e onde fazer alterações para mudar seu funcionamento.

Os programas que escrevemos até agora ficaram em um único módulo em um único
arquivo. À medida que o projeto cresce, convém organizar o código dividindo-o em
vários módulos e depois em vários arquivos. Um pacote pode conter vários crates
binários e, opcionalmente, um crate de biblioteca. À medida que o pacote cresce,
você pode extrair partes dele para crates separados que se tornam dependências
externas. Este capítulo aborda todas essas técnicas. Para projetos muito grandes
compostos de um conjunto de pacotes inter-relacionados que evoluem juntos, o
Cargo oferece workspaces, que abordaremos em [“Workspaces do
Cargo”][workspaces]<!-- ignore --> no Capítulo 14.

Também discutiremos o encapsulamento dos detalhes de implementação, que permite
reutilizar o código em um nível mais alto: depois que você implementar uma
operação, outro código poderá chamar o seu por meio da interface pública sem
precisar saber como a implementação funciona. A maneira como você escreve o
código define quais partes são públicas para uso por outros códigos e quais são
detalhes privados de implementação que você se reserva o direito de alterar.
Essa é outra maneira de limitar a quantidade de detalhes que você precisa ter em
mente.

Um conceito relacionado é o escopo: o contexto aninhado em que o código é
escrito tem um conjunto de nomes definidos como “no escopo”. Ao ler, escrever e
compilar código, programadores e compiladores precisam saber se determinado nome
em certo ponto se refere a uma variável, função, struct, enum, módulo, constante
ou outro item e o que esse item significa. Você pode criar escopos e alterar
quais nomes estão dentro ou fora do escopo. Não é possível ter dois itens com o
mesmo nome no mesmo escopo. Há ferramentas para resolver conflitos de nomes.

O Rust tem vários recursos que permitem gerenciar a organização do código,
inclusive quais detalhes são expostos, quais são privados e quais nomes estão em
cada escopo nos seus programas. Esses recursos, às vezes chamados coletivamente
de _sistema de módulos_, incluem:

* **Pacotes**: Um recurso do Cargo que permite compilar, testar e compartilhar
  crates
* **Crates**: Uma árvore de módulos que produz uma biblioteca ou um executável
* **Módulos e use**: Permitem controlar a organização, o escopo e a privacidade
  dos caminhos
* **Caminhos**: Uma forma de nomear um item, como uma struct, uma função ou um
  módulo

Neste capítulo, abordaremos todos esses recursos, discutiremos como interagem e
explicaremos como usá-los para gerenciar o escopo. Ao final, você deverá ter uma
compreensão sólida do sistema de módulos e saber trabalhar com escopos como um
profissional!

[workspaces]: ch14-03-cargo-workspaces.html
