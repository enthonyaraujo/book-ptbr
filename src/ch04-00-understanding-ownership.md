# Entendendo o ownership

O ownership é o recurso mais singular do Rust e tem implicações profundas para o
restante da linguagem. Ele permite que o Rust ofereça garantias de segurança de
memória sem precisar de um coletor de lixo, por isso é importante entender como
funciona. Neste capítulo, falaremos sobre ownership e vários recursos
relacionados: empréstimos, slices e a maneira como o Rust dispõe os dados na
memória.
