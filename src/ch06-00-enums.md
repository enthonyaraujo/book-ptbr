# Enums e correspondência de padrões

Neste capítulo, veremos as enumerações, também chamadas de _enums_. Os enums
permitem definir um tipo enumerando suas variantes possíveis. Primeiro,
definiremos e usaremos um enum para mostrar como ele pode codificar um
significado junto com os dados. Em seguida, exploraremos um enum particularmente
útil, chamado `Option`, que expressa que um valor pode ser algo ou nada. Depois,
veremos como a correspondência de padrões na expressão `match` facilita a
execução de códigos diferentes para valores distintos de um enum. Por fim,
veremos como a construção `if let` oferece outra forma idiomática, conveniente e
concisa de lidar com enums no código.
