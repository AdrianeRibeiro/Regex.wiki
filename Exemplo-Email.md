Regex que verifica o email de usuários e extrai o nome dele.

Requisitos:
- O email deve ter um @ e terminar com caelum.com.br ou alura.com.br. 
- O nome do usuário (tudo antes do @) tem apenas letras minúsculas, pode ter um número no final e tem de 5 a 15 caractere


super.mario@caelum.com.br extrai super.mario

donkey.kong@alura.com.br extrai donkey.kong

bowser1@alura.com.br extrai bowser1


**Regex:**

`([a-z.]{4,14}[a-z\d])@(?:caelum.com.br|alura.com.br)`
