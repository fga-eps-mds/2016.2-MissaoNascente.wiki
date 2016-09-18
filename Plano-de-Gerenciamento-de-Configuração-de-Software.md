### Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|25/08/2016| 1.0 | Adicionando os tópicos do documento | Renata Soares|
|25/08/2016| 2.0 | Introdução | Renata Soares|
|26/08/2016| 3.0 | Gerenciamento da Configuração de _Software_ e descrição/práticas das ferramentas _Git_/_Github_| Renata Soares|
|29/08/2016| 4.0 | _Jenkins_, _deployment_, adição de imagem| Renata Soares|
|05/09/2016| 5.0 | Revisão do Escopo| Renata Soares|
|13/09/2016| 6.0 | Revisão | Sabryna Sousa|
| 18/05/2016 | 7.0 | Atualizando o nome do aplicativo | Renata Soares |

-----

[1. Introdução](#1-introdução)   
* [1.1 Propósito](#11-propósito) 
* [1.2 Escopo](#12-escopo)
* [1.3 Visão Geral](#13-visão-geral)   
* [1.4 Referências bibliográficas](#14-referências-bibliográficas)   
   
[2. Gerenciamento da Configuração de _Software_](#2-gerenciamento-da-configuração-de-software)    
[3. Ferramentas](#3-ferramentas)     

* [3.1 _Jenkins_](#12-jenkins)   
* [3.2 _Git/GitHub_](#12-git-github)     
[4. _Deployment_](#4-deployment)    


-----

### 1. Introdução
#### 1.1 Propósito
Este plano de gerência especificará todas as práticas e ferramentas que serão utilizadas na configuração do Missão Nascente visando a rastreabilidade da evolução do sistema, pois o desenvolvimento ocorrerá em múltiplas diretrizes, e a disponibilização do _software_ para se tornar acessível ao público.

#### 1.2 Escopo

O plano possui descrições sobre todas as práticas que serão usadas no gerenciamento de configuração de _software_ e quais políticas e ferramentas serão necessárias. 

#### 1.3 Visão geral

Primeiramente, serão apresentas as atividades planejadas para o gerenciamento, depois serão apresentadas as ferramentas utilizadas e as principais práticas relacionadas e uma descrição do planejamento do _deployment_ do projeto.

#### 1.4 Referências bibliográficas
* SANTOS, R. S.; PEREIRA, P. L. Git básico. Disponível em: [Git Básico](https://pt.wikiversity.org/wiki/Git_b%C3%A1sico). Acesso em: 26 de agosto de 2016.

### 2. Gerenciamento da Configuração de _Software_

O gerenciamento da configuração de _software_ adotará algumas práticas que serão apresentadas neste tópico baseadas na característica do projeto de obter vários desenvolvedores com múltiplas linhas de desenvolvimento e uma integração constante de entregas para evolução do sistema.  
Será realizada uma integração contínua utilizando a ferramenta _Jenkins_ que irá garantir que toda vez que uma nova entrega for incluída ao sistema passe por todos os testes de forma a evitar erros no projeto.      
Outra prática que será incorporada ao projeto é o controle de versão de forma que todos os integrantes possam ter o histórico, a data, a descrição, os responsáveis e o escopo de cada versão. Essa prática facilita a manutenção do _software_, o gerenciamento da equipe, a mesclagem das múltiplas diretrizes do projeto e a autonomia dos desenvolvedores, pois qualquer mudança que seja realizada no repositório local do desenvolvedor não interferirá sobre os demais repositórios (remotos e locais). 

### 3. Ferramentas   
#### 3.1 _Jenkins_   

Será utilizado o _Jenkins_ como ferramenta para a integração contínua. Esta ferramenta automatiza várias atividades como o processo de _build_, _deploy_ e testes. Além de executar automaticamente essas atividades, possui um _feedback_ do projeto que demonstra se a integração contínua falhou ou foi executada com sucesso.

#### 3.2 _Git_/_GitHub_  

Será utilizado o _Git_ que é um sistema de controle de versão e o _GitHub_ que hospeda na _web_ os repositórios _Git_. As práticas e padrões que serão adotadas nestas ferramentas estão descritas abaixo.

##### 3.2.1 Repositórios do projeto

O projeto possuirá dois repositórios remotos: um oficial e um para o desenvolvimento. O repositório oficial conterá todos os códigos revisados pela equipe de gerência do projeto e o repositório para desenvolvimento será utilizado no cotidiano dos desenvolvedores. Essa decisão facilita o fluxo de aprovação do código que será descrito no tópico 3.2.5. O nome do repositório remoto oficial será "_official_" e o nome do repositório remoto para desenvolvimento será "_development_". A imagem abaixo representa de forma gráfica os dois repositórios remotos do projeto.   
![Remotos](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/imagens/fork.png)

##### 3.2.2 Política de _branches_

Ambos repositórios possuirão duas _branches_ principais: a _master_ e a _devel_. A _branch_ master conterá a última versão mais estável do projeto e a branch _devel_ será utilizada para integração das funcionalidades e teste antes de ser incorporada à _master_. Nenhum _commit_ poderá ser integrado diretamente na _master_.    
No repositório de desenvolvimento, as _branches_ serão criadas e nomeadas de acordo com os casos de uso (na metodologia tradicional) ou com as _issues_ (na metodologia ágil). Os padrões dos nomes dessas _branches_ estão descritas abaixo:

O nome da _branch_, <b>na metodologia tradicional</b>, deve seguir o seguinte padrão:  
UC< número do caso de uso conforme foram priorizados >-< Descrição breve composta pelo nome do caso de uso sempre iniciado com letra maiúscula e em inglês >.   
<b>Exemplo </b>: "UC01-MaintainUser".    
 
O nome da _branch_, <b> na metodologia ágil</b>, deve seguir o seguinte padrão:   
US< número da história de usuário conforme foram priorizadas >-< Descrição breve composta pelo trecho da história de usuário que está entre "desejo" e "para" sempre iniciado com letra maiúscula e em inglês >.   
<b>Exemplo</b>: "US01-StartAdventure".  

##### 3.2.3 Uso das _issues_ na metodologia ágil

Na segunda parte do projeto, todas as histórias de usuário se tornarão _issues_ do projeto. As _issues_ serão cadastradas em ambos repositórios e o nome deverá seguir o seguinte padrão: < número identificador de acordo com a priorização > - < Texto composto pela história de usuário sempre iniciado com letra maiúscula >. <b>Exemplo</b>: "01 - Eu, como usuário, desejo realizar cadastro para interagir com o sistema". Quando a funcionalidade referente à _issue_ for integrada ao projeto, a mesma deverá ser fechada.
 
##### 3.2.4 _Commits_

Os desenvolvedores devem _commitar_ sempre que construírem um componente da funcionalidade descrita no nome da _branch_ que funcione.   
As mensagens dos _commits_ deverão seguir o seguinte padrão: < Descrição do escopo do _commit_ em inglês sempre iniciado de letra maiúscula e com um verbo no gerúndio >. <b>Exemplo</b>: "Making user class".

##### 3.2.5 Política de aprovação do código

No repositório para desenvolvimento, todas as funcionalidades desenvolvidas nas _branches_ que estejam finalizadas devem ser integradas à _branch devel_. Quando a funcionalidade integrada à _devel_ estiver estável e testada, deverá ser realizado um _pull request_ para o repositório remoto oficial. O _label_ do _pull request_ deve ser igual ao nome do caso de uso desenvolvido (na metodologia tradicional) ou igual à história de usuário desenvolvida (na metodologia ágil). A equipe de gerência ficará responsável por revisar os _pull requests_ e integrar na _devel_ do repositório remoto oficial. Quando a _branch devel_ estiver estável, completa com todas as funcionalidades da iteração (na metodologia tradicional) ou da _sprint_ (na metodologia ágil) e testada, será integrada à _branch master_ do repositório remoto oficial.

### 4. _Deployment_   

O aplicativo ficará hospedado na _Google Play_ para se tornar acessível ao público. Para isso, o executável do aplicativo será comprimido em APK (Android Package) e cadastrado na _Google Play_.
