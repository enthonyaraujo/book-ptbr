## Características das linguagens orientadas a objetos

Não há consenso na comunidade de programação sobre quais recursos uma linguagem
precisa ter para ser considerada orientada a objetos. O Rust recebe influência
de muitos paradigmas de programação, incluindo a POO. Por exemplo, exploramos os
recursos provenientes da programação funcional no Capítulo 13. Pode-se
argumentar que as linguagens de POO têm certas características em comum, a
saber, objetos, encapsulamento e herança. Vamos examinar o que significa cada
uma dessas características e se o Rust oferece suporte a ela.

### Objetos contêm dados e comportamento

O livro _Design Patterns: Elements of Reusable Object-Oriented Software_, de
Erich Gamma, Richard Helm, Ralph Johnson e John Vlissides (Addison-Wesley,
1994), conhecido informalmente como o livro do _Gang of Four_, é um catálogo de
padrões de projeto orientados a objetos. Ele define a POO da seguinte maneira:

> Programas orientados a objetos são constituídos de objetos. Um **objeto**
> reúne tanto os dados quanto os procedimentos que operam sobre esses dados. Os
> procedimentos costumam ser chamados de **métodos** ou **operações**.

Segundo essa definição, o Rust é orientado a objetos. Structs e enums contêm
dados, e blocos `impl` fornecem métodos para structs e enums. Embora structs e
enums com métodos não sejam _chamados_ de objetos, eles oferecem a mesma
funcionalidade, de acordo com a definição de objetos do Gang of Four.

### Encapsulation That Hides Implementation Details

Outro aspecto comumente associado à POO é a ideia de _encapsulamento_, que
significa que os detalhes de implementação de um objeto não são acessíveis ao
código que usa esse objeto. Portanto, a única maneira de interagir com um objeto
é por meio de sua API pública. O código que usa o objeto não deve poder acessar
seus componentes internos e alterar dados ou comportamentos diretamente. Isso
permite ao programador alterar e refatorar os componentes internos de um objeto
sem precisar mudar o código que o utiliza.

Discutimos como controlar o encapsulamento no Capítulo 7. Podemos usar a
palavra-chave `pub` para decidir quais módulos, tipos, funções e métodos do
nosso código devem ser públicos e, por padrão, todo o restante é privado. Por
exemplo, podemos definir uma struct `AveragedCollection` que tenha um campo
contendo um vetor de valores `i32`. A struct também pode ter um campo que
contenha a média dos valores do vetor, o que significa que a média não precisa
ser calculada sob demanda sempre que alguém precisar dela. Em outras palavras,
`AveragedCollection` armazenará em cache a média calculada para nós. A Listagem
18-1 contém a definição da struct `AveragedCollection`.

<Listing number="18-1" file-name="src/lib.rs" caption="Uma struct `AveragedCollection` que mantém uma lista de inteiros e a média dos itens da coleção">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-01/src/lib.rs}}
```

</Listing>

A struct é marcada com `pub` para que outros trechos de código possam usá-la,
mas os campos dentro dela permanecem privados. Isso é importante neste caso
porque queremos garantir que, sempre que um valor for adicionado à lista ou
removido dela, a média também seja atualizada. Fazemos isso implementando os
métodos `add`, `remove` e `average` na struct, como mostra a Listagem 18-2.

<Listing number="18-2" file-name="src/lib.rs" caption="Implementações dos métodos públicos `add`, `remove` e `average` em `AveragedCollection`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-02/src/lib.rs:here}}
```

</Listing>

Os métodos públicos `add`, `remove` e `average` são as únicas maneiras de
acessar ou modificar dados em uma instância de `AveragedCollection`. Quando um
item é adicionado a `list` usando o método `add` ou removido usando o método
`remove`, as respectivas implementações chamam o método privado
`update_average`, que se encarrega de atualizar também o campo `average`.

Deixamos os campos `list` e `average` privados para que não haja como o código
externo adicionar itens ao campo `list` ou removê-los dele diretamente. Caso
contrário, o campo `average` poderia ficar desatualizado quando `list` mudasse.
O método `average` retorna o valor do campo `average`, permitindo que o código
externo leia `average`, mas não o modifique.

Como encapsulamos os detalhes de implementação da struct `AveragedCollection`,
podemos facilmente alterar aspectos como a estrutura de dados no futuro. Por
exemplo, poderíamos usar um `HashSet<i32>` em vez de um `Vec<i32>` para o campo
`list`. Desde que as assinaturas dos métodos públicos `add`, `remove` e
`average` permanecessem as mesmas, o código que usa `AveragedCollection` não
precisaria mudar. Se, em vez disso, tornássemos `list` público, esse não seria
necessariamente o caso. Como `HashSet<i32>` e `Vec<i32>` têm métodos diferentes
para adicionar e remover itens, o código externo provavelmente teria de mudar se
modificasse `list` diretamente.

Se o encapsulamento é um requisito para que uma linguagem seja considerada
orientada a objetos, então o Rust atende a esse requisito. A opção de usar ou
não `pub` em diferentes partes do código possibilita o encapsulamento dos
detalhes de implementação.

### Herança como sistema de tipos e como forma de compartilhar código

A _herança_ é um mecanismo pelo qual um objeto pode herdar elementos da
definição de outro objeto, obtendo assim os dados e o comportamento do objeto
pai sem que você precise defini-los novamente.

Se uma linguagem precisa ter herança para ser orientada a objetos, então o Rust
não é uma linguagem desse tipo. Não há como definir uma struct que herde os
campos e as implementações de métodos da struct pai sem usar uma macro.

No entanto, se você está acostumado a ter a herança entre suas ferramentas de
programação, pode usar outras soluções em Rust, dependendo do motivo pelo qual
pensou em recorrer à herança.

Há dois motivos principais para escolher a herança. Um deles é a reutilização de
código. Você pode implementar um determinado comportamento para um tipo, e a
herança permite reutilizar essa implementação para um tipo diferente. É possível
fazer isso de forma limitada em código Rust usando implementações padrão de
métodos de traits, que você viu na Listagem 10-14 quando adicionamos uma
implementação padrão do método `summarize` à trait `Summary`. Qualquer tipo que
implementasse a trait `Summary` teria o método `summarize` disponível sem nenhum
código adicional. Isso é semelhante a uma classe pai ter uma implementação de um
método e uma classe filha que herda dela também ter a implementação desse
método. Também podemos sobrescrever a implementação padrão do método `summarize`
quando implementamos a trait `Summary`, o que é semelhante a uma classe filha
sobrescrever a implementação de um método herdado de uma classe pai.

O outro motivo para usar herança está relacionado ao sistema de tipos e consiste
em permitir que um tipo filho seja usado nos mesmos lugares que o tipo pai. Isso
também é chamado de _polimorfismo_, o que significa que você pode substituir
vários objetos uns pelos outros em tempo de execução se eles compartilharem
certas características.

> ### Polimorfismo
>
> Para muitas pessoas, polimorfismo é sinônimo de herança. Mas na verdade é um
> conceito mais geral que se refere a código capaz de trabalhar com dados de
> múltiplos tipos. No caso da herança, esses tipos geralmente são subclasses.
>
> O Rust, por sua vez, usa genéricos para abstrair os diferentes tipos possíveis
> e limites de traits para impor restrições ao que esses tipos devem fornecer.
> Às vezes, isso é chamado de _polimorfismo paramétrico limitado_.

Ao não oferecer herança, o Rust optou por um conjunto diferente de vantagens e
desvantagens. Com a herança, muitas vezes há o risco de compartilhar mais código
do que o necessário. Nem sempre as subclasses devem compartilhar todas as
características de sua classe pai, mas com herança é o que acontece. Isso pode
tornar o projeto de um programa menos flexível. Também introduz a possibilidade
de chamar nas subclasses métodos que não fazem sentido ou que causam erros por
não se aplicarem à subclasse. Além disso, algumas linguagens só permitem
_herança simples_ (o que significa que uma subclasse só pode herdar de uma
classe), restringindo ainda mais a flexibilidade do projeto de um programa.

Por esses motivos, o Rust adota uma abordagem diferente, usando objetos de trait
em vez de herança para obter polimorfismo em tempo de execução. Vamos ver como
funcionam os objetos de trait.
