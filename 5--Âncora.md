`\b` **é uma âncora que seleciona um word boundary, isso é o início ou fim da palavra**

<br>

`\B` **usada para encontrar sílaba no meu de uma palavra.**

Exemplo:

Alvo: português proporcional compor

Pattern: \Bpor\B

Seleciona: português pro**por**cional compor

<br>

`^` **é uma âncora que seleciona o início da string alvo**

Exemplo: 

Caused by: com.mysql.jdbc.exceptions.jdbc4.CommunicationsException: Communications link failure

`^Caused by:.*` Deve iniciar por `Caused by:` e `.*` captura o resto da string

<br>

`$` **é uma âncora que seleciona o fim do alvo**

Exemplo:

Alvos: Data: 02/09/1964 ou Data:02/09/1964

`^Data:[\s]?[0-9]{2}\/[0-9]{2}\/[0-9]{4}$`