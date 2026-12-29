# Projeto final: criação de um servidor web com várias threads

Foi uma longa jornada, mas chegamos ao fim do livro. Neste capítulo,
construiremos mais um projeto juntos para demonstrar alguns dos conceitos que
abordamos nos capítulos finais e recapitular algumas lições anteriores.

Para nosso projeto final, criaremos um servidor web que diz “Hello!” e tem a
aparência da Figura 21-1 em um navegador web.

Este é nosso plano para construir o servidor web:

1. Aprender um pouco sobre TCP e HTTP.
2. Escutar conexões TCP em um socket.
3. Analisar um pequeno número de requisições HTTP.
4. Criar uma resposta HTTP adequada.
5. Melhorar a vazão de nosso servidor com um pool de threads.

<img alt="Captura de tela de um navegador web acessando o endereço 127.0.0.1:8080 e exibindo uma página da web com o conteúdo textual “Hello! Hi from Rust”" src="img/trpl21-01.png" class="center" style="width: 50%;" />

<span class="caption">Figura 21-1: Nosso último projeto em conjunto</span>

Antes de começarmos, devemos mencionar dois detalhes. Primeiro, o método que
usaremos não será a melhor maneira de construir um servidor web com Rust.
Membros da comunidade publicaram vários crates prontos para produção,
disponíveis no [crates.io](https://crates.io/), que fornecem implementações de
servidores web e pools de threads mais completas do que as que construiremos. No
entanto, nossa intenção neste capítulo é ajudar você a aprender, e não seguir o
caminho mais fácil. Como o Rust é uma linguagem de programação de sistemas,
podemos escolher o nível de abstração com que queremos trabalhar e descer a um
nível mais baixo do que seria possível ou prático em outras linguagens.

Segundo, não usaremos async e await aqui. Construir um pool de threads já é um
desafio grande o suficiente por si só, sem acrescentar a construção de um
runtime assíncrono! No entanto, indicaremos como async e await poderiam se
aplicar a alguns dos mesmos problemas que veremos neste capítulo. Afinal, como
observamos no Capítulo 17, muitos runtimes assíncronos usam pools de threads
para gerenciar seu trabalho.

Portanto, escreveremos manualmente o servidor HTTP básico e o pool de threads
para que você possa aprender as ideias e técnicas gerais por trás dos crates que
talvez use no futuro.
