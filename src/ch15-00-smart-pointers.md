# Ponteiros inteligentes

Ponteiro é um conceito geral que designa uma variável que contém um endereço de
memória. Esse endereço faz referência a outros dados, ou “aponta” para eles. O
tipo de ponteiro mais comum em Rust é a referência, que você conheceu no
Capítulo 4. As referências são indicadas pelo símbolo `&` e tomam emprestado o
valor para o qual apontam. Elas não têm nenhuma capacidade especial além de
fazer referência a dados e não têm custo adicional.

Já os _ponteiros inteligentes_ são estruturas de dados que agem como um
ponteiro, mas também têm metadados e recursos adicionais. O conceito de ponteiro
inteligente não é exclusivo do Rust. Os ponteiros inteligentes surgiram em C++ e
existem também em outras linguagens. O Rust tem vários ponteiros inteligentes
definidos na biblioteca padrão que oferecem funcionalidades além das fornecidas
pelas referências. Para explorar o conceito geral, examinaremos alguns exemplos
diferentes de ponteiros inteligentes, incluindo um tipo de ponteiro inteligente
com _contagem de referências_. Esse ponteiro permite que os dados tenham vários
proprietários ao acompanhar o número de proprietários e liberar os dados quando
não restar nenhum proprietário.

Em Rust, com seu conceito de ownership e empréstimo, há uma diferença adicional
entre referências e ponteiros inteligentes. Enquanto as referências apenas tomam
dados emprestados, em muitos casos os ponteiros inteligentes _são proprietários_
dos dados para os quais apontam.

Os ponteiros inteligentes costumam ser implementados usando structs. Ao
contrário de uma struct comum, os ponteiros inteligentes implementam as traits
`Deref` e `Drop`. A trait `Deref` permite que uma instância da struct do
ponteiro inteligente se comporte como uma referência, de modo que você possa
escrever código que funcione tanto com referências quanto com ponteiros
inteligentes. A trait `Drop` permite personalizar o código executado quando uma
instância do ponteiro inteligente sai de escopo. Neste capítulo, discutiremos
essas duas traits e demonstraremos por que são importantes para os ponteiros
inteligentes.

Como o padrão de ponteiro inteligente é um padrão de projeto geral usado com
frequência em Rust, este capítulo não abordará todos os ponteiros inteligentes
existentes. Muitas bibliotecas têm seus próprios ponteiros inteligentes, e você
pode até escrever os seus. Abordaremos os ponteiros inteligentes mais comuns da
biblioteca padrão:

- `Box<T>`, para alocar valores no heap
- `Rc<T>`, um tipo com contagem de referências que permite múltiplos
  proprietários
- `Ref<T>` e `RefMut<T>`, acessados por meio de `RefCell<T>`, um tipo que impõe
  as regras de empréstimo em tempo de execução em vez de em tempo de compilação

Além disso, abordaremos o padrão de _mutabilidade interior_, em que um tipo
imutável expõe uma API para modificar um valor interno. Também discutiremos os
ciclos de referências, como podem causar vazamentos de memória e como evitá-los.

Vamos começar!
