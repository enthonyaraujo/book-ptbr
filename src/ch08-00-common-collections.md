# Coleções comuns

A biblioteca padrão de Rust inclui várias estruturas de dados muito úteis
chamadas _coleções_. A maioria dos outros tipos de dados representa um valor
específico, mas as coleções podem conter vários valores. Ao contrário do que
ocorre com os tipos nativos array e tupla, os dados para os quais essas coleções
apontam são armazenados no heap, o que significa que a quantidade de dados não
precisa ser conhecida em tempo de compilação e pode aumentar ou diminuir durante
a execução do programa. Cada tipo de coleção tem recursos e custos diferentes, e
escolher uma coleção adequada à situação em que você se encontra é uma
habilidade que você desenvolverá com o tempo. Neste capítulo, vamos discutir
três coleções usadas com muita frequência em programas Rust:

- Um _vetor_ permite armazenar um número variável de valores lado a lado.
- Uma _string_ é uma coleção de caracteres. Já mencionamos o tipo `String`, mas
  neste capítulo vamos falar dele em profundidade.
- Um _hash map_ permite associar um valor a uma chave específica. É uma
  implementação particular da estrutura de dados mais geral chamada _mapa_.

Para conhecer os outros tipos de coleções que a biblioteca padrão oferece,
consulte [a documentação][collections].

Vamos discutir como criar e atualizar vetores, strings e hash maps, bem como o
que torna cada um deles especial.

[collections]: ../std/collections/index.html
