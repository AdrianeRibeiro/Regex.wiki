**Regex CPF:**

João Fulano,123.456.789-00,21 de Maio de 1993,(21) 3079-9987,Rua do Ouvidor,50,20040-030,Rio de Janeiro

`\d\d\d\.\d\d\d\.\d\d\d-\d\d -> ruim, usar quantifier`

`\d{3}\.\d{3}\.\d{3}-\d{2}`

<br>

**Regex CNPJ:** 

15.123.321/8883-22

`\d{2}\.\d{3}\.\d{3}/\d{4}-\d{2}`

<br>

**Regex IP:**

126.1.112.34

128.126.12.244

192.168.0.34

Cada grupo pode ter de um a três algarismos.
 
`\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}`

<br>


