## Leitura de um arquivo

Agora vamos adicionar funcionalidade para ler o arquivo especificado no
argumento `file_path`. Primeiro, precisamos de um arquivo de exemplo para
testar: usaremos um arquivo com uma pequena quantidade de texto em múltiplas
linhas, com algumas palavras repetidas. A Listagem 12-3 tem um poema de Emily
Dickinson que funcionará bem! Crie um arquivo chamado _poem.txt_ no nível raiz
do seu projeto e insira o poema “I’m Nobody! Who are you?”

<Listing number="12-3" file-name="poem.txt" caption="Um poema de Emily Dickinson é um bom caso de teste.">

```text
{{#include ../listings/ch12-an-io-project/listing-12-03/poem.txt}}
```

</Listing>

Com o texto no arquivo, edite _src/main.rs_ e adicione código para ler o
arquivo, conforme mostrado na Listagem 12-4.

<Listing number="12-4" file-name="src/main.rs" caption="Leitura do conteúdo do arquivo especificado pelo segundo argumento">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-04/src/main.rs:here}}
```

</Listing>

Primeiro, incluímos uma parte relevante da biblioteca padrão com uma instrução
`use`: precisamos de `std::fs` para manipular arquivos.

Em `main`, a instrução `fs::read_to_string` recebe o `file_path`, abre o arquivo
e retorna um valor do tipo `std::io::Result<String>` que contém o conteúdo do
arquivo.

Após isso, novamente adicionamos uma instrução temporária `println!` que imprime
o valor de `contents` após o arquivo ser lido, para que possamos verificar se o
programa está funcionando até o momento.

Vamos executar este código com qualquer string como primeiro argumento de linha
de comando (pois ainda não implementamos a parte de busca) e o arquivo
_poem.txt_ como segundo argumento:

```console
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-04/output.txt}}
```

Ótimo! O código leu e depois imprimiu o conteúdo do arquivo. Mas o código possui
alguns defeitos. Atualmente, a função `main` tem múltiplas responsabilidades:
geralmente, as funções são mais claras e fáceis de manter se cada função for
responsável por apenas uma ideia. O outro problema é que não estamos tratando os
erros da forma mais adequada. O programa ainda é pequeno, então esses defeitos
não são um grande problema, mas à medida que o programa crescer, será mais
difícil consertá-los de forma limpa. É uma boa prática começar a refatorar cedo
durante o desenvolvimento de um programa, pois é muito mais fácil refatorar
quantidades menores de código. Vamos fazer isso a seguir.
