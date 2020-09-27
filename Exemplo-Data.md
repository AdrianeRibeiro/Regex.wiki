**01 de março de 1995**

`[0-3]?\d\s+de\s+[A-Za-z][a-zç]{1,8}\s+de\s+[12]\d{3}`

`[0-3]?\d` pega os dias com um ou dois dígitos, mas o primeiro dia pode ser apenas 0, 1, 2 ou 3.

`\s+` um ou mais whitespace

`[A-Za-z]` primeira letra pode ser maiuscula e minuscula. `[a-zç]{1,8}` um mês escrito tem no máximo 8 caracteres (depois da primeira letra)

`[12]\d{3}`o ano deve começar com 1 ou 2 seguido por 3 dígitos