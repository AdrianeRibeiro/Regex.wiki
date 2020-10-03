Nico Steppat|14/05/1977|Rua Buarque de Macedo|50|22222-222|Rio de Janeiro

Regex: `([\w\s]+)\|\d{2}/\d{2}/\d{4}\|([\w\s]+)\|(\d{1,4})\|(\d{5}-\d{3})\|([\w\s]{10,})`

<br>

**Pouco claro!!**

<br>

var nome_ou_rua = `([\w\s]+)`

var barra = `\|`

var data_nascimento = `\d{2}/\d{2}/\d{4}`

var numero = `(\d{1,4})`

var cep = `(\d{5}-\d{3})`

var cidade = `([\w\s]{10,})`
