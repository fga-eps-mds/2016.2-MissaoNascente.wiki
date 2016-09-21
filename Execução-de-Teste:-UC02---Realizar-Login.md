### Testes UC02

|    Casos de Teste    |  Entrada  | Classes de Equivalência Válidas | Classes de Equivalência Inválidas 
|:----------:|:--------:|:---------------------------:|:-------------:|:----------:
| TC UC 02   |   _E-mail_   |     _E-mail_ previamente cadastrado no sistema.   |  _E-mail_ não cadastrado no sistema. Espaços em branco ou campo nulo. A inexistência de pelo menos um “@” e um “.”
| TC UC 02   |   Senha   |     Texto com no mínimo 6 e no máximo 12 caracteres alfanuméricos, compatível com a senha cadastrada previamente.   |  Espaços em branco ou sem preenchimento, caracteres especiais, senha com menos de 6 caracteres ou com mais de 12 caracteres. Senha diferente da cadastrada para o _E-mail_ inserido.

####Resultados: 
|    Casos de Teste    |  Entrada  | Resultado Esperado | Resultado Obtido | Status 
|:----------:|:--------:|:---------------------------:|:-------------:|:----------:|:--------------:|
| TC  01   |   _Login_ realizado com os campos válidos   |   _Login_ realizado com sucesso  |   Nenhuma mensagem de erro é mostrada ao usuário. Sendo ele redirecionado para a tela principal.     |  OK
| TC  02   |   Campos necessários para realizar o _login_ inválidos  |  Falha ao realizar _login_    |     Mensagem de erro informando que algum dos campos estão inválidos.    |   OK
