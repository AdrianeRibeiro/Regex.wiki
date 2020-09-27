<br>

**CPF com Formatação:**

123.456.789-00

`\d\d\d\.\d\d\d\.\d\d\d-\d\d -> ruim, usar quantifier`

`\d{3}\.\d{3}\.\d{3}-\d{2}`

Usando classe de caracter:

`[0-9]{3}\.[0-9]{3}\.[0-9]{3}-[0-9]{2}`

<br>

**CPF sem Formatação:**

12345678900

`\d{3}\.?\d{3}\.?\d{3}-?\d{2}`
`\d{3}\.{0,1}\d{3}\.{0,1}\d{3}-{0,1}\d{2}`

<br>
