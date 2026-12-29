# Um projeto de E/S: criação de um programa de linha de comando

Este capítulo recapitula as muitas habilidades que você adquiriu até agora e
explora mais alguns recursos da biblioteca padrão. Vamos criar uma ferramenta de
linha de comando que interage com a entrada e a saída de arquivos e da linha de
comando para praticar alguns dos conceitos do Rust que você já domina.

A velocidade, a segurança, a geração de um único binário e o suporte a várias
plataformas tornam o Rust uma linguagem ideal para criar ferramentas de linha de
comando. Por isso, em nosso projeto, criaremos nossa própria versão da clássica
ferramenta de busca de linha de comando `grep` (**g**lobally search a
**r**egular **e**xpression and **p**rint). No caso de uso mais simples, `grep`
procura uma string específica em um arquivo especificado. Para isso, `grep`
recebe como argumentos um caminho de arquivo e uma string. Em seguida, lê o
arquivo, encontra as linhas que contêm a string passada como argumento e imprime
essas linhas.

Ao longo do caminho, mostraremos como fazer nossa ferramenta de linha de comando
usar os recursos do terminal que muitas outras ferramentas de linha de comando
usam. Leremos o valor de uma variável de ambiente para permitir que o usuário
configure o comportamento da ferramenta. Também imprimiremos as mensagens de
erro no fluxo de erro padrão do console (`stderr`) em vez de na saída padrão
(`stdout`) para que, por exemplo, o usuário possa redirecionar a saída
bem-sucedida para um arquivo e ainda ver as mensagens de erro na tela.

Andrew Gallant, membro da comunidade Rust, já criou uma versão muito rápida e
repleta de recursos de `grep`, chamada `ripgrep`. Em comparação, nossa versão
será bastante simples, mas este capítulo lhe dará parte dos conhecimentos
básicos necessários para entender um projeto real como `ripgrep`.

Nosso projeto `grep` combinará vários conceitos que você aprendeu até agora:

- Organização do código ([Capítulo 7][ch7]<!-- ignore -->)
- Uso de vetores e strings ([Capítulo 8][ch8]<!-- ignore -->)
- Tratamento de erros ([Capítulo 9][ch9]<!-- ignore -->)
- Uso de traits e lifetimes quando apropriado ([Capítulo
  10][ch10]<!-- ignore -->)
- Escrita de testes ([Capítulo 11][ch11]<!-- ignore -->)

Também apresentaremos brevemente as closures, os iteradores e os objetos de
trait, que o [Capítulo 13][ch13]<!-- ignore --> e o [Capítulo
18][ch18]<!-- ignore --> abordarão em detalhes.

[ch7]: ch07-00-managing-growing-projects-with-packages-crates-and-modules.html
[ch8]: ch08-00-common-collections.html
[ch9]: ch09-00-error-handling.html
[ch10]: ch10-00-generics.html
[ch11]: ch11-00-testing.html
[ch13]: ch13-00-functional-features.html
[ch18]: ch18-00-oop.html
