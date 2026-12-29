# Escrita de testes automatizados

Em seu ensaio de 1972, “The Humble Programmer”, Edsger W. Dijkstra disse que
“testar programas pode ser uma maneira muito eficaz de mostrar a presença de
bugs, mas é irremediavelmente inadequado para mostrar sua ausência”. Isso não
significa que não devamos tentar testar o máximo possível!

A _correção_ dos nossos programas é a medida em que nosso código faz o que
pretendemos que faça. O Rust foi projetado com grande preocupação com a correção
dos programas, mas a correção é complexa e difícil de provar. O sistema de tipos
do Rust assume uma parte enorme desse trabalho, mas não consegue detectar tudo.
Por isso, o Rust inclui suporte à escrita de testes automatizados de software.

Digamos que escrevamos uma função `add_two` que soma 2 a qualquer número que lhe
seja passado. A assinatura dessa função aceita um inteiro como parâmetro e
retorna um inteiro como resultado. Quando implementamos e compilamos essa
função, o Rust faz todas as verificações de tipos e de empréstimos que você
aprendeu até agora para garantir, por exemplo, que não estejamos passando um
valor de `String` ou uma referência inválida para essa função. Mas o Rust _não
consegue_ verificar se essa função fará exatamente o que pretendemos, que é
retornar o parâmetro mais 2 em vez de, digamos, o parâmetro mais 10 ou o
parâmetro menos 50! É aí que entram os testes.

Podemos escrever testes que verifiquem, por exemplo, que, quando passamos `3` à
função `add_two`, o valor retornado é `5`. Podemos executar esses testes sempre
que fizermos alterações no código para garantir que nenhum comportamento correto
já existente tenha mudado.

Saber testar é uma habilidade complexa. Embora não possamos abordar em um único
capítulo todos os detalhes de como escrever bons testes, neste capítulo
discutiremos o funcionamento dos recursos de teste do Rust. Falaremos sobre as
anotações e macros disponíveis para escrever seus testes, o comportamento padrão
e as opções oferecidas para executá-los e como organizá-los em testes unitários
e testes de integração.
