# Uso de structs para estruturar dados relacionados

Uma _struct_, ou _estrutura_, é um tipo de dado personalizado que permite reunir
e nomear vários valores relacionados que formam um grupo com significado
próprio. Se você conhece alguma linguagem orientada a objetos, uma struct é
semelhante aos atributos de dados de um objeto. Neste capítulo, veremos as
semelhanças e diferenças entre tuplas e structs para aproveitar o que você já
sabe e demonstrar quando as structs são uma maneira melhor de agrupar dados.

Demonstraremos como definir e instanciar structs. Discutiremos como definir
funções associadas, especialmente o tipo de função associada chamado de
_método_, para especificar o comportamento associado a um tipo struct. As
structs e os enums (discutidos no Capítulo 6) são os elementos básicos para
criar novos tipos no domínio do seu programa e aproveitar ao máximo a
verificação de tipos do Rust em tempo de compilação.
