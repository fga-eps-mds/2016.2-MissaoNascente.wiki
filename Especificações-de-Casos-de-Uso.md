### Histórico de Revisões

|    Data    |  Versão  |          Descrição          |     Autor     |
|:----------:|:--------:|:---------------------------:|:-------------:|
| 27/08/2016 |   0.1    |      Início do documento  e Realizar Login  |  Roger Lenke  |
| 27/08/2016 |   0.2    |      Acessar Almanaque      |  Igor Gabriel  |
| 27/08/2016 |   0.3    |      Acessar Elemento      |  João Paulo Nunes Soares  |
| 27/08/2016 |   0.4    |      Registrar Elemento      |  Allan Jefrey  |
| 28/08/2016 |   0.5    |      Manter Usuário      |  Ronyell Henrique  |
| 28/08/2016 |   0.6    |      Manter Usuário      | Hugo Alves  |

-----

[UC 01 - Manter Usuário](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/UC-01---Manter-Usu%C3%A1rio)  
[UC 02 - Realizar Login](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/UC-02---Realizar-Login)  
[UC 03 - Acessar Almanaque](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/UC-03---Acessar-Almanaque)  
[UC 04 - Acessar Elemento](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/UC-04---Acessar-Elemento)  
[UC 05 - Registrar Elemento](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/UC-05---Registrar-Elemento)  

------------------------------------
###UC 01 - Manter Usuário
* Descrição
 - <p align = "justify">Este caso de uso é destinado ao usuário que quer usufruir da aplicação e o permite criar, excluir e/ou editar o próprio perfil. 
 
* Atores    
 - <p align = "justify">Usuário.


* Fluxos de Eventos
  1. Fluxo Principal
    - <p align = "justify">Este fluxo é iniciado no momento em que o usuário abre o aplicativo no dispositivo mobile, não é cadastrado e deseja se cadastra.
      1. <p align = "justify">Usuário abre o aplicativo. [FA01] [FA02][FA03]
      2. <p align = "justify">Usuário toca no botão que o redirecionará para a tela de registro. 
      3. <p align = "justify">Na tela de registro, serão requisitados o e-mail, senha e um nickname para o usuário.
      4. <p align = "justify">O usuário preenche todos os campos.
      5. <p align = "justify">O sistema valida os campos. [FE01][FE02][FE03]
      6. <p align = "justify">O caso de uso é encerrado.

  2. Fluxos Alternativos
    - <p align = "justify">[FA01] - Este fluxo é iniciado no momento em que o usuário abre o aplicativo no dispositivo mobile.
      1. <p align = "justify">Usuário abre o aplicativo.
      2. <p align = "justify">O usuário toca no botão que o redirecionará para a tela de confirmação da Google Play Games.
      3. <p align = "justify">O usuário aceita os termos.
      4. <p align = "justify">O caso de uso é encerrado.

    - <p align = "justify">[FA02] - Excluir Conta.
      1. <p align = "justify">O Usuário toca o botão de configurações que o redirecionará para a tela de configurações.
      2. <p align = "justify">O Usuário toca no botão de excluir conta.
      3. <p align = "justify">Uma tela de confirmação é aberta.
      4. <p align = "justify">O usuário retorna a tela de escolha entre Login e Cadastro.

    - <p align = "justify">[FA03] - Editar dados
      1. <p align = "justify">Usuário toca o botão de configurações que o redirecionará para  a tela de configurações.
      2. <p align = "justify">Na tela de configurações o usuário toca o botão de editar nickname.
      3. <p align = "justify">O sistema abre uma caixa de texto.
      4. <p align = "justify">O usuário escreve um novo nickname.
      5. <p align = "justify">O sistema valida o nickname.[RN01][FE04]

  3. Fluxo de Exceção
    - <p align = "justify">[FE01] - Validação de *e-mail*.
      <p align = "justify">No passo 5 do fluxo principal, o usuário preenche o campo *e-mail* de maneira inválida. O sistema retorna ao passo 3.
    - <p align = "justify">[FE02] - Validação de senha.
      <p align = "justify">No passo 5 do fluxo principal, o usuário preenche o campo senha de maneira  inválida ou diferente do campo confirmação da senha. O sistema retorna ao passo 3.
    - <p align = "justify">[FE03] - Validação de *nickname*.
      <p align = "justify">No passo 5 do fluxo principal, o usuário preenche o campo de *nickname* de maneira inválida. O sistema retorna ao passo 3.
    - <p align = "justify">[FE04] - Validação de *nickname*.
      <p align = "justify">No passo 5 do fluxo alternativo 03, o usuário preenche o campo de nickname de maneira inválida ou que conste no banco de dados. O sistema retorna ao passo 3 do fluxo alternativo 03.

* Regras de Negócio

  1. [RN01] - **Dados Cadastrais**


| Nome do Campo | Formato | Obrigatoriedade |
|:-------------:|:-------:|:---------------:|
| _E-mail_      | _exemplo@dominio_ | Sim |
| _Nickname_| Texto com no mínimo 3 e no máximo 10 caracteres alfanuméricos | Sim |
| Senha | Texto com no mínimo 6 e no máximo 12 caracteres alfanuméricos | Sim |
| Confirmação da senha | Idêntico ao campo Senha | Sim |

* Condições Prévias
  1. **Realizar _Login_**
    - <p align = "justify">Caso o usuário queira atualizar, ver ou excluir seu perfil, é necessário que o usuário tenha realizado o cadastro no *software*.

* Condições Posteriores
  1. **Redirecionar para o perfil de usuário**
    - <p align = "justify">Ao final desse caso de uso, o usuário deverá ser redirecionado para a tela de configuração.

<br>
###UC 02 - Realizar Login
* Descrição
  - <p align = "justify">Este caso de uso é destinado aos usuários que desejam usufruir das funcionalidades do (NOME DO APP). Para tal, estes terão que acessar o aplicativo com a conta que registraram, fornecendo _e-mail_ e senha.

* Atores
  - <p align = "justify">Usuário.

* Fluxos de Eventos
  1. Fluxo Principal
    - <p align = "justify">Este fluxo é iniciado no momento em que o usuário abre o aplicativo. 
      1. <p align = "justify">O usuário inicia o aplicativo.
      2. <p align = "justify">O usuário toca o botão para realizar _login_, que o redireciona para tela de _login_.
      3. <p align = "justify">Nesta tela serão pedidos o _e-mail_ e a senha do usuário.
      4. <p align = "justify">O usuário preenche os campos e toca no botão _Login_.
      5. <p align = "justify">O sistema valida os campos. [FE01]
      6. <p align = "justify">O caso de uso é encerrado.
  2. Fluxos de Exceção
    - [FE01] - Validação de _e-mail_ e senha
      1. <p align = "justify">No passo **e** do fluxo principal, o sistema verifica se o *e-mail* e a senha são inválidos [RN01] ou não constam na base de dados. O sistema retorna ao passo **c** do fluxo principal.
* Regras de Negócio

  1. [RN01] - **Validação de informações**


| Nome do Campo | Formato | Obrigatoriedade |
|:-------------:|:-------:|:---------------:|
| _E-mail_      | _exemplo@dominio_ | Sim |
| Senha | Texto com no mínimo 6 e no máximo 12 caracteres alfanuméricos | Sim |


* Condições Prévias
  1. **Manter Usuário**
    - <p align = "justify">O usuário precisa ser cadastrado no sistema para realizar *login* no aplicativo.

* Condições Posteriores
  - <p align = "justify">Ao final deste caso de uso o usuário deve ser redirecionado para o Menu Principal do aplicativo.

<br>
###UC 03 - Acessar Almanaque
* Descrição
  - <p align = "justify">Este caso de uso é destinado ao usuário que deseja acessar seu almanaque, que irá conter todos os seus elementos que foram registrados durante a exploração na trilha.

* Atores
  - <p align = "justify">Usuário.

* Fluxos de Eventos
  1. Fluxo Principal
     - <p align = "justify">Este fluxo se inicia no Menu Principal do jogo, onde o usuário toca o botão para acessar o almanaque. 
        1. <p align = "justify">No Menu Principal, o usuário toca no botão “Acessar Almanaque”, que o redireciona para a tela do almanaque.
        2. <p align = "justify">O usuário visualiza o almanaque.
        3. <p align = "justify">O caso de uso é encerrado.

* Condições Prévias
  1. **Realizar _Login_**
    - <p align = "justify">Para poder visualizar o almanaque, o usuário deve ter realizado _login_ no sistema.

* Condições Posteriores
  - <p align = "justify">Após acessar o almanaque, o usuário pode acessar um elemento registrado.
  - <p align = "justify">Após acessar o almanaque, o usuário pode trocar a visualização para diferentes livros.

<br>
###UC 04 - Acessar Elemento
* Descrição
  - <p align = "justify">O acesso ao elemento está relacionado à a visualização das informações detalhadas do elemento.

* Atores
  - <p align = "justify">Usuário.

* Fluxos de Eventos
  1. Fluxo Principal
     - <p align = "justify">Este fluxo se inicia na tela do almanaque, onde o usuário pode tocar no elemento para acessá-lo. 
        1. <p align = "justify">Na tela do almanaque, o usuário toca no elemento que deseja visualizar.
        2. <p align = "justify">O usuário obtém as informações do elemento, como a data em que foi registrado.
        3. <p align = "justify">O caso de uso é encerrado.

* Condições Prévias
  1. **Realizar _Login_**
    - <p align = "justify">Para poder acessar o elemento, o usuário deve ter realizado login no sistema.
  2. **Registrar Elemento**
    - <p align = "justify">Para poder acessar o elemento, é necessário que o usuário tenha registrado um elemento.
  3. **Acessar Almanaque**
    - <p align = "justify">Para poder acessar o elemento, é necessário que o usuário tenha acessado o almanaque.

* Condições Posteriores
  - <p align = "justify">Após acessar o elemento, o usuário pode retornar ao almanaque.

<br>
###UC 05 - Registrar Elemento

* Descrição
  - <p align = "justify">Este caso de uso permite ao usuário ler o _QR Code_ do elemento com a câmera do celular e receber as informações correspondentes ao processamento do registro.

* Atores
  - <p align = "justify">Usuário.

* Fluxos de Eventos
  1. Fluxo Principal
    - <p align = "justify">Este fluxo é iniciado no momento em que o usuário toca o botão correspondente ao registro de elemento. 
      1. <p align = "justify">O usuário toca o botão.
      2. <p align = "justify">A câmera é aberta no modo leitura de _QR Code_.
      3. <p align = "justify">O usuário registra o elemento. [FA01]
      4. <p align = "justify">A tela de resumo das informações do elemento registrado é aberta.
      5. <p align = "justify">O Usuário toca o botão de confirmação.
      6. <p align = "justify">O usuário é redirecionado para o Menu Principal novamente.
      7. <p align = "justify">O caso de uso é encerrado.
  2. Fluxos Alternativos
    - [FA01] - Este fluxo é iniciado quando o usuário registra um mesmo elemento mais de uma vez.
      1. <p align = "justify">Abre-se uma tela informando ao usuário que o elemento já foi registrado.
      2. <p align = "justify">O Usuário toca o botão de confirmação.
      3. <p align = "justify">O usuário é redirecionado para o Menu Principal novamente.
      4. <p align = "justify">O caso de uso é encerrado.

* Condições Prévias
  1. **Realizar Login**
    - <p align = "justify">Para poder registrar o elemento, o usuário deve ter realizado login no sistema.

* Condições Posteriores
  - <p align = "justify">Após registrar o elemento, o usuário pode retornar ao Menu Principal novamente.