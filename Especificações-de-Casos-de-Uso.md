### Histórico de Revisões

|    Data    |  Versão  |          Descrição          |     Autor     |
|:----------:|:--------:|:---------------------------:|:-------------:|
| 27/08/2016 |   0.1    |      Início do documento  e Realizar Login  |  Roger Lenke  |
| 27/08/2016 |   0.2    |      Acessar Almanaque      |  Igor Gabriel  |
| 27/08/2016 |   0.3    |      Acessar Elemento      |  João Paulo Nunes Soares  |


-----

[UC 01 - Manter Usuário](#uc-01-manter-usuário)  
[UC 02 - Realizar Login](#uc-02-realizar-login)  
[UC 03 - Acessar Almanaque](#uc-03-acessar-almanaque)  
[UC 04 - Acessar Elemento](#uc-04-acessar-elemento)  
[UC 05 - Registrar Elemento](#uc-05-registrar-elemento)  

------------------------------------
###UC 01 - Manter Usuário
###UC 02 - Realizar Login
* Descrição
  - <p align = "justify">Este caso de uso é destinado aos usuários que desejam usufruir das funcionalidades do (NOME DO APP). Para tal, estes terão que acessar o aplicativo com a conta que registraram, fornecendo _e-mail_ e senha.
* Fluxos de Eventos
  1. Fluxo Principal
    - <p align = "justify">Este fluxo é iniciado no momento em que o usuário abre o aplicativo. 
      1. <p align = "justify">O usuário inicia o aplicativo.
      2. <p align = "justify">O usuário toca o botão para realizar _login_, que o redireciona para tela de _login_.
      3. <p align = "justify">Nesta tela serão pedidos o _e-mail_ e a senha do usuário.
      4. <p align = "justify">O usuário preenche os campos e toca no botão _Login_.
      6. <p align = "justify">O sistema valida os campos. [FE01]
      7. <p align = "justify">O caso de uso é encerrado.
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
  - <p align = "justify">Ao final deste caso de uso o usuário deve ser redirecionado para o menu do aplicativo.

###UC 03 - Acessar Almanaque
* Descrição
  - <p align = "justify">Este caso de uso é destinado ao usuário que deseja acessar seu almanaque, que irá conter todos os seus elementos que foram registrados durante a exploração na trilha.
* Atores
  - <p align = "justify">Usuário.
* Fluxos de Eventos
  1. Fluxo Principal
     - <p align = "justify">Este fluxo se inicia no menu inicial do jogo, onde o usuário toca o botão para acessar o almanaque. 
        1. <p align = "justify">No menu inicial, o usuário toca no botão “Acessar Almanaque”, que o redireciona para a tela do almanaque.
        2. <p align = "justify">O usuário visualiza o almanaque.
        3. <p align = "justify">O caso de uso é encerrado.

* Condições Prévias
  1. **Realizar _Login_**
    - <p align = "justify">Para poder visualizar o almanaque, o usuário deve ter realizado _login_ no sistema.

* Condições Posteriores
  - <p align = "justify">Após acessar o almanaque, o usuário pode acessar um elemento registrado.
  - <p align = "justify">Após acessar o almanaque, o usuário pode trocar a visualização para diferentes livros.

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