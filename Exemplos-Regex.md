<br>

**CPF com Formatação:**

123.456.789-00

`\d\d\d\.\d\d\d\.\d\d\d-\d\d -> ruim, usar quantifier`

`\d{3}\.\d{3}\.\d{3}-\d{2}`

<br>

**CPF sem Formatação:**

12345678900

`\d{3}\.?\d{3}\.?\d{3}-?\d{2}`
`\d{3}\.{0,1}\d{3}\.{0,1}\d{3}-{0,1}\d{2}`

<br>

**CNPJ:** 

15.123.321/8883-22

`\d{2}\.\d{3}\.\d{3}/\d{4}-\d{2}`

<br>

**IP:**

126.1.112.34

128.126.12.244

192.168.0.34

Cada grupo pode ter de um a três algarismos.
 
`\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}`

<br>


