### 1. Informações Principais
####1. Descrição
Este caso de uso é destinado ao usuário que quer usufruir da aplicação. Ele o permite criar, excluir e/ou editar o próprio perfil.
####2. Atores
Explorador.
###2. Fluxo de Eventos
####1. Fluxo Principal

<p align = "justify">Este fluxo é iniciado no momento em que o usuário abre o aplicativo no dispositivo mobile, não é cadastrado e deseja se cadastrar.

 1. <p align = "justify">Usuário abre o aplicativo. [FA01] [FA02][FA03]
 2. <p align = "justify">Usuário toca no botão que o redirecionará para a tela de registro. 
 3. <p align = "justify">Na tela de registro, serão requisitados o _e-mail_, senha e um _nickname_ para o usuário.
 4. <p align = "justify">O usuário preenche todos os campos.
 5. <p align = "justify">O sistema valida os campos. [FE01][FE02][FE03]
 6. <p align = "justify"> O sistema redireciona o usuário para a tela de Menu Principal.
 7. <p align = "justify">O caso de uso é encerrado.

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
 3. <p align = "justify">Uma tela exigindo confirmação da senha aparece.
 4. <p align = "justify">O usuário digita a senha.
 5. <p align = "justify">O sistema valida a senha digitada [RN01][FE04]
 6. <p align = "justify">O usuário retorna a tela de escolha entre _Login_ e Cadastro.
 7. <p align = "justify"> O caso de uso é encerrado.

<p align = "justify">[FA03] - Editar dados

 1. <p align = "justify">Usuário toca o botão de configurações que o redirecionará para  a tela de configurações.
 2. <p align = "justify">Na tela de configurações o usuário toca o botão de editar _nickname_.
 3. <p align = "justify">O sistema abre uma caixa de texto.
 4. <p align = "justify">O usuário escreve um novo _nickname_ e pressiona o botão _OK_.
 5. <p align = "justify">O sistema valida o _nickname_.[RN01][FE05]
 6. <p align = "justify">O caso de uso é encerrado.

####3. Fluxo de Exceção
<p align = "justify">[FE01] - Validação de *e-mail*.
 * <p align = "justify">No passo 5 do fluxo principal, o usuário preenche o campo e-mail de maneira inválida. O sistema retorna ao passo 3.

<p align = "justify">[FE02] - Validação de senha.
* <p align = "justify">No passo 5 do fluxo principal, o usuário preenche o campo senha de maneira inválida ou diferente do campo confirmação da senha. O sistema retorna ao passo 3.

<p align = "justify">[FE03] - Validação de *nickname*.
* <p align = "justify">No passo 5 do fluxo principal, o usuário preenche o campo de *nickname* de maneira inválida. O sistema retorna ao passo 3.

<p align = "justify">[FE04] - Validação de senha.
* <p align = "justify">No passo 5 do fluxo alternativo **Excluir Conta**, o usuário preenche o campo de senha de maneira inválida. O sistema retorna ao passo 3 do mesmo fluxo.

<p align = "justify">[FE05] - Validação de *nickname*.
* <p align = "justify">No passo 5 do fluxo alternativo 03, o usuário preenche o campo de *nickname* de maneira inválida ou que conste no banco de dados. O sistema retorna ao passo 3 do fluxo alternativo 3.

###3. Regras de Negócio
 1. [RN01] - **Dados Cadastrais**


| Nome do Campo | Formato | Obrigatoriedade |
|:-------------:|:-------:|:---------------:|
| _E-mail_      | _exemplo@dominio_ | Sim |
| _Nickname_| Texto com no mínimo 3 e no máximo 10 caracteres alfanuméricos | Sim |
| Senha | Texto com no mínimo 6 e no máximo 12 caracteres alfanuméricos | Sim |
| Confirmação da senha | Idêntico ao campo Senha | Sim |

###4. Condições Prévias
  1. **Realizar _Login_**
    <p align = "justify">Caso o usuário queira atualizar, ver ou excluir seu perfil, é necessário que o usuário tenha realizado o cadastro no *software*.

###5. Condições Posteriores
1. **Redirecionar para o perfil de usuário**
    <p align = "justify">Ao final desse caso de uso, o usuário deverá ser redirecionado para a tela de configuração.


[Voltar ao início](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Especificações-de-Casos-de-Uso)