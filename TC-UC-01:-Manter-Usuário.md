### TC 01 - Usuário cadastrado com sucesso

#### 1. TC 01 - Descrição
<p align = "justify">Testa se o cadastro do usuário foi realizado.

#### 2. TC 01 - Pré-Condições
<p align = "justify"> Preencher todos os campos de forma válida e ter conexão com a _internet_.

#### 3. TC 01 - Pós-Condições
<p align = "justify"> O usuário poderá visualizar seus dados, editá-los  e excluir sua conta.

#### 4. TC 01 - Dados Necessários
<p align = "justify"> *E-mail*, *nickname*, senha.

----

### TC 02 - Falha no cadastramento do usuário

#### 1. TC 02 - Descrição
<p align = "justify">Testa se o cadastro não foi realizado com sucesso.

#### 2. TC 02 - Pré-Condições
<p align = "justify">Não preenchimento dos campos de forma válida, ou preencher os campos com dados de um usuário já cadastrado, ou falha na conexão com a _internet_.

#### 3. TC 02 - Pós-Condições
<p align = "justify"> Usuário receberá uma mensagem de erro.

#### 4. TC 02 - Dados Necessários
<p align = "justify"> *E-mail*, *nickname*, senha.

----

### TC 03 - Dados editados com sucesso

#### 1. TC 03 - Descrição
<p align = "justify">Testa se os dados foram alterados com sucesso.

#### 2. TC 03 - Pré-Condições
<p align = "justify">Após logar-se e tentar editar o *nickname*, preencher a janela de forma válida e ter conexão com a _internet_.

#### 3. TC 03 - Pós-Condições
<p align = "justify">O *nickname* do usuário deverá ter sido alterado.

#### 4. TC 03 - Dados Necessários
<p align = "justify">*Nickname*.

----

### TC 04 - Falha em editar dados

#### 1. TC 04 - Descrição
<p align = "justify">Testa se os dados não foram alterados.

#### 2. TC 04 - Pré-Condições
<p align = "justify">Após logar-se e tentar editar o *nickname*, preencher a janela de forma inválida ou *nickname* já presente no banco de dados ou falha na conexão com a _internet_.

#### 3. TC 04 - Pós-Condições
<p align = "justify">O sistema deve exibir um aviso informando ao usuário que a troca não foi realizada.

#### 4. TC 04 - Dados Necessários
<p align = "justify">*Nickname*.

----

### TC 05 - Conta excluída com sucesso

#### 1. TC 05 - Descrição
<p align = "justify">Testa se a conta do usuário foi deletada.

#### 2. TC 05 - Pré-Condições
<p align = "justify">Após logar-se e tentar excluir a conta, preencher o campo de confirmação de senha e ter conexão com a _internet_.

#### 3. TC 05 - Pós-Condições
<p align = "justify">O sistema deve exibir um aviso informando ao usuário que a conta foi deletada, e redirecioná-lo para a tela inicial do aplicativo.

#### 4. TC 05 - Dados Necessários
<p align = "justify">Nenhum.

----

### TC 06 - Conta não excluída

#### 1. TC 06 - Descrição
<p align = "justify">Testa se a conta do usuário não pode ser deletada.

#### 2. TC 06 - Pré-Condições
<p align = "justify">Após logar-se e tentar excluir a conta, preencher o campo senha de maneira inválida ou não possuir conexão com a _internet_.

#### 3. TC 06 - Pós-Condições
<p align = "justify">O sistema deve exibir um aviso informando que a conta não foi excluída, e que não existe conexão ou que a senha foi digitada incorretamente. Além disso, o sistema deve redirecionar o usuário para a tela inicial do aplicativo.

#### 4. TC 06 - Dados Necessários
<p align = "justify">Nenhum.


[Voltar ao início](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Especificações-de-Casos-de-Teste)  

