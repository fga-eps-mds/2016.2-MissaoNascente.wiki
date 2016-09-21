#### Testes UC01

#####Classes de Equivalência:

|    Casos de Teste    |  Entrada  | Classes de Equivalência Válidas | Classes de Equivalência Inválidas 
|:----------:|:--------:|:---------------------------:|:-------------:|:----------:
| TC UC 01   |   Nickname   |     Texto com no mínimo 3 e no máximo 10 caracteres alfanuméricos   |  Espaços em branco ou sem preenchimento, caracteres especiais, nomes com menos de 3 caracteres ou com mais de 10 caracteres
| TC UC 01   |   Senha   |     Texto com no mínimo 6 e no máximo 12 caracteres alfanuméricos   |  Espaços em branco ou sem preenchimento, caracteres especiais, senha com menos de 6 caracteres ou com mais de 12 caracteres.Senha diferente da presente no campo de confirmação
| TC UC 01   |   E-mail   |     _E-mail_ contendo no mínimo 3 caracteres. Sendo permitido o uso de caracteres alfanuméricos e símbolos especiais.|  Espaços em branco, campo nulo. A inexistência de pelo menos um "@" e um "."

####Resultados: 
|    Casos de Teste    |  Entrada  | Resultado Esperado | Resultado Obtido | Status 
|:----------:|:--------:|:---------------------------:|:-------------:|:----------:|:--------------:|
| TC  01   |   Nickname válido   |   O nome do usuário é cadastrado  |   Nenhuma mensagem de erro  é mostrada ao usuário.      |  OK
| TC  02   |   Nickname inválido  |  O sistema notifica no campo que o nickname é inválido e aguarda um novo nickname    |     Uma mensagem que o nickname é inválido é mostrada ao usuário    |   OK
| TC  02   |   Nickname já cadastrado  |     O sistema retorna uma mensagem informando que este nickname já foi cadastrado   |   Uma mensagem informando que o nickname inserido já foi cadastrado é mostrada ao usuário | OK
| TC  01   |   Senha válida   |  A senha do usuário é cadastrada      |    Nenhuma mensagem de erro é mostrada ao usuário    | OK
| TC  02   |   Senha inválida   |   O sistema notifica no campo que a senha é inválida e aguarda uma nova senha     |     Uma mensagem informando que um dos campos de senha é inválido é mostrada ao usuário.    | OK
| TC  01   |   Nickname   |        |         |
| TC  01   |   Nickname   |        |         |
| TC  01   |   Nickname   |        |         |