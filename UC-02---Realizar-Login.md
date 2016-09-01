### 1. Informações Principais
####1. Descrição
<p align = "justify">Este caso de uso é destinado aos usuários que desejam usufruir das funcionalidades do (NOME DO APP). Para tal, estes terão que acessar o aplicativo com a conta que registraram, fornecendo _e-mail_ e senha.
####2. Atores
<p align = "justify">Usuário.
###2. Fluxo de Eventos
####1. Fluxo Principal
<p align = "justify">Este fluxo é iniciado no momento em que o usuário abre o aplicativo. 
 1. <p align = "justify">O usuário inicia o aplicativo.
 2. <p align = "justify">O usuário toca o botão para realizar _login_, que o redireciona para tela de _login_.
 3. <p align = "justify">Nesta tela serão pedidos o _e-mail_ e a senha do usuário.
 4. <p align = "justify">O usuário preenche os campos e toca no botão _Login_.
 5. <p align = "justify">O sistema valida os campos. [FE01]
 6. <p align = "justify">O caso de uso é encerrado.

####3. Fluxo de Exceção
 1. [FE01] - Validação de _e-mail_ e senha
   1. <p align = "justify">No passo **e** do fluxo principal, o sistema verifica se o *e-mail* e a senha são inválidos [RN01] ou não constam na base de dados. O sistema retorna ao passo **c** do fluxo principal.

###3. Regras de Negócio
1. [RN01] - **Validação de informações**


| Nome do Campo | Formato | Obrigatoriedade |
|:-------------:|:-------:|:---------------:|
| _E-mail_      | _exemplo@dominio_ | Sim |
| Senha | Texto com no mínimo 6 e no máximo 12 caracteres alfanuméricos | Sim |

###4. Condições Prévias

  1. **Manter Usuário**
  <p align = "justify">O usuário precisa ser cadastrado no sistema para realizar *login* no aplicativo.

###5. Condições Posteriores
<p align = "justify">Ao final deste caso de uso o usuário deve ser redirecionado para o Menu Principal do aplicativo.

[Voltar ao início](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Especificações-de-Casos-de-Uso)