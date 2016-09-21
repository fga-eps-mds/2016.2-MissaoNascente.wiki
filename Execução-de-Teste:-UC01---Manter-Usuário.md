#### Testes UC01

#####Classes de Equivalência:

|    Casos de Teste    |  Entrada  | Classes de Equivalência Válidas | Classes de Equivalência Inválidas 
|:----------:|:--------:|:---------------------------:|:-------------:|:----------:
| TC UC 01   |   _Nickname_   |     Texto com no mínimo 3 e no máximo 10 caracteres alfanuméricos   |  Espaços em branco ou sem preenchimento, caracteres especiais, nomes com menos de 3 caracteres ou com mais de 10 caracteres
| TC UC 01   |   Senha   |     Texto com no mínimo 6 e no máximo 12 caracteres alfanuméricos   |  Espaços em branco ou sem preenchimento, caracteres especiais, senha com menos de 6 caracteres ou com mais de 12 caracteres.Senha diferente da presente no campo de confirmação
| TC UC 01   |   E-mail   |     _E-mail_ contendo no mínimo 3 caracteres. Sendo permitido o uso de caracteres alfanuméricos e símbolos especiais.|  Espaços em branco, campo nulo. A inexistência de pelo menos um "@" e um "."

####Resultados: 
|    Casos de Teste    |  Entrada  | Resultado Esperado | Resultado Obtido | Status 
|:----------:|:--------:|:---------------------------:|:-------------:|:----------:|:--------------:|
| TC  01   |   _Nickname_ válido   |   O nome do usuário é cadastrado  |   Nenhuma mensagem de erro  é mostrada ao usuário.      |  OK
| TC  02   |   _Nickname_ inválido  |  O sistema notifica no campo que o nickname é inválido e aguarda um novo nickname    |     Uma mensagem que o _nickname_ é inválido é mostrada ao usuário    |   OK
| TC  02   |   _Nickname_ já cadastrado  |     O sistema retorna uma mensagem informando que este _nickname_ já foi cadastrado   |   Uma mensagem informando que o _nickname_ inserido já foi cadastrado é mostrada ao usuário | OK
| TC  01   |   Senha válida   |  A senha do usuário é cadastrada      |    Nenhuma mensagem de erro é mostrada ao usuário    | OK
| TC  02   |   Senha inválida   |   O sistema notifica no campo que a senha é inválida e aguarda uma nova senha     |     Uma mensagem informando que um dos campos de senha é inválido é mostrada ao usuário    | OK
| TC  01   |   _E-mail_ válido   |  O e-mail é cadastrado      |     Nenhuma mensagem de erro é mostrada ao usuário.    | OK
| TC  02   |   _E-mail_ inválido   |   O sistema notifica no campo que o e-mail é inválido e espera um novo e-mail.     |   Uma mensagem informando que o e-mail inserido é inválido é mostrada ao usuário     | OK
| TC  02   |   _E-mail_ já cadastrado   |    O sistema retorna uma mensagem informando que este e-mail já foi cadastrado.    |     Uma mensagem informando que o e-mail inserido já foi cadastrado é mostrada ao usuário    | OK
| TC  03   |   _Nickname_   |    O _nickname _do usuário deve ser alterado.    |   O _nickname _foi alterado com sucesso.      | OK
| TC  04   |   _Nickname_   |   Deve se mostrar uma mensagem informando que o novo _nickname_ é inválido     | Uma mensagem informando que o _nickname_ inserido é inválido foi mostrada     | OK
| TC  05   |   Senha   |   A conta do usuário é deletada do banco de dados      |   A conta foi deletada dos registros.Uma mensagem informando que foi excluída foi mostrada e o usuário é levada a tela inicial      | OK
| TC  06   |   Senha   |  A conta do usuário não é deletada do banco e uma mensagem informando o erro é mostrada.      |    A conta não foi deletada e uma mensagem informando o acontecimento foi mostrada.     |OK