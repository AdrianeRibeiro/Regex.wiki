**01 de março de 1995**

`[0-3]?\d\s+de\s+[A-Za-z][a-zç]{1,8}\s+de\s+[12]\d{3}`

`[0-3]?\d` pega os dias com um ou dois dígitos, mas o primeiro dia pode ser apenas 0, 1, 2 ou 3.

`\s+` um ou mais whitespace

`[A-Za-z]` primeira letra pode ser maiuscula e minuscula. `[a-zç]{1,8}` um mês escrito tem no máximo 8 caracteres (depois da primeira letra)

`[12]\d{3}`o ano deve começar com 1 ou 2 seguido por 3 dígitos

<br>

**Pode ser confuso de entender!!!**

Uma forma fácil de melhorar a legibilidade seria usar algumas variáveis auxiliares: 

`var DIA  = "[0-3]?\d"; `

`var _DE_ = "\s+de\s+";`

`var MES  = "[A-Za-z][a-zç]{1,8}";`

`var ANO  = "[12]\d{3}";`

`var stringRegex = DIA + _DE_ +  MES + _DE_ + ANO;`

`var objetoRegex  = new RegExp(stringRegex, 'g');`
