### 1. Informações Principais
####1. Descrição
Este caso de uso é destinado ao usuário que quer usufruir da aplicação. Ele o permite criar, excluir e/ou editar o próprio perfil.
####2. Atores
Usuário.
###2. Fluxo de Eventos
####1. Fluxo Principal

<p align = "justify">Este fluxo é iniciado no momento em que o usuário abre o aplicativo no dispositivo mobile, não é cadastrado e deseja se cadastrar.

 1. <p align = "justify">Usuário abre o aplicativo. [FA01] [FA02][FA03]
 2. <p align = "justify">Usuário toca no botão que o redirecionará para a tela de registro. 
 3. <p align = "justify">Na tela de registro, serão requisitados o _e-mail_, senha e um _nickname_ para o usuário.
 4. <p align = "justify">O usuário preenche todos os campos.
 5. <p align = "justify">O sistema valida os campos. [FE01][FE02][FE03]
 6. <p align = "justify">O caso de uso é encerrado.

####2. Fluxos Alternativos

<p align = "justify">[FA01] - Este fluxo é iniciado no momento em que o usuário abre o aplicativo no dispositivo mobile.

 1. <p align = "justify">Usuário abre o aplicativo.
 2. <p align = "justify">O usuário toca no botão que o redirecionará para a tela de confirmação da _Google Play Games_.
 3. <p align = "justify">O usuário é redirecionado para a tela de confirmação da _Google Play Games_.
 4. <p align = "justify">O usuário aceita os termos.
 5. <p align = "justify">O caso de uso é encerrado.

<p align = "justify">[FA02] - Excluir Conta.

 1. <p align = "justify">O Usuário toca o botão de configurações que o redirecionará para a tela de configurações.
 2. <p align = "justify">O Usuário toca no botão de excluir conta.
 3. <p align = "justify">Uma tela de confirmação é aberta.
 4. <p align = "justify">O usuário retorna a tela de escolha entre _Login_ e Cadastro.

<p align = "justify">[FA03] - Editar dados

 1. <p align = "justify">Usuário toca o botão de configurações que o redirecionará para  a tela de configurações.
 2. <p align = "justify">Na tela de configurações o usuário toca o botão de editar _nickname_.
 3. <p align = "justify">O sistema abre uma caixa de texto.
 4. <p align = "justify">O usuário escreve um novo _nickname_.
 5. <p align = "justify">O sistema valida o _nickname_.[RN01][FE04]

####3. Fluxo de Exceção
###3. Regras de Negócio
###4. Condições Prévias
###5. Condições Posteriores

[Voltar ao início](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Especificações-de-Casos-de-Uso)