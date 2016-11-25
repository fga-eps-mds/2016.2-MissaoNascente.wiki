### Histórico de Revisões

|    Data    |  Versão  |          Descrição          |     Autor     |
|:----------:|:--------:|:---------------------------:|:-------------:|
| 22/08/2016 |   1.0    |      Início do documento    |  Roger Lenke  |
| 26/08/2016 |   2.0    |      Introdução  e Representação da Arquitetura  | Roger Lenke |
| 26/08/2016 |   3.0    |      Restrições e Metas de Arquitetura  | Ronyell Henrique |
| 26/08/2016 |   4.0    |      Visões de Caso de Uso  | João Paulo Nunes Soares |
| 26/08/2016 |   5.0    |      Descrição dos Casos de Uso  | Igor Gabriel  |
| 26/08/2016 |   6.0    |      Tamanho e Desempenho  | Allan Jefrey  |
| 26/08/2016 |   7.0    |            Qualidade       | Hugo Alves |
| 07/09/2016 | 8.0 | Diagrama de Classes, Pacotes e de Arquitetura | Roger Lenke, Allan Jefrey |
| 08/09/2016 | 9.0 | DER, Modelo Lógico | Ronyell Henrique, João Paulo, Igor Gabriel |
| 08/09/2016 | 10.0 | Banco de dados | Hugo Alves |
| 08/09/2016 | 11.0 | Visão Lógica | Allan Jefrey |
| 15/09/2016 | 12.0 | DER,Modelo Lógico | Ronyell Henrique |
| 20/09/2016| 13.0 | Diagrama de Classes | Roger Lenke |
| 23/11/2016 | 14.0 | Diagrama de Classes do pacote Model | Renata Soares |
| 24/11/2016 | 15.0 | Diagrama de Classes do pacote Controller | Renata Soares |
| 24/11/2016 | 16.0 | Diagrama de Classes dos pacotes Dao e View | Mateus Manuel |
| 25/11/2016 | 17.0 | Diagrama de Pacotes | Igor Gabriel, João Paulo |
| 25/11/2016 | 18.0 | Representação Arquitetura,DER,Modelo Lógico | João Paulo |

-----

[1. Introdução](#1-introdução)  
[2. Representação da Arquitetura](#2-representação-da-arquitetura)  
[3. Restrições e Metas Arquiteturais](#3-restrições-e-metas-arquiteturais)  
[4. Visão de Casos de Uso](#4-visão-de-casos-de-uso)  
[5. Visão Lógica](#5-visão-lógica)  
[6. Tamanho e Desempenho](#6-tamanho-e-desempenho)  
[7. Qualidade](#7-qualidade)  

------------------------------------

### 1. Introdução
#### 1.1 Finalidade
<p align ="justify">Este documento tem como objetivo apresentar uma visão da arquitetura escolhida para o _software_. Para isso são utilizadas abordagens diversas em diferentes aspectos do sistema, de modo a explicitar as decisões arquiteturais que foram tomadas pela equipe durante a definição do escopo.
#### 1.2 Escopo
<p align = "justify">O documento explora a arquitetura do aplicativo Missão Nascente, para sistemas _Android_, explicitando suas características, metas e restrições arquiteturais.

<br>
### 2. Representação da Arquitetura

<p align = "justify">A arquitetura utilizada no Missão Nascente será o _MVC_ com algumas modificações. Além das camadas clássicas existentes neste (_model, view, controller_), será utilizada uma estrutura extra, denominada _DAO_.<br>
Nesta arquitetura, a _view_ corresponde a interface que o aplicativo terá. Esta é responsável por mostrar as informações presentes na _model_, e também por receber entradas. A _model_ é a camada que armazena os dados de recursos do aplicativo, além de conter suas validações. As entradas recebidas são manipuladas pela _controller_, que faz a comunicação entre os dois níveis anteriores.<br>
_DAO_, ou _Data Access Object_, é o padrão que será utilizado para a execução de comandos do banco de dados _SQLite_ e acesso à informações que nele estiverem, como as informações do usuário.


![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/imagens/StructureDiagram2.jpeg)

<br>
### 3. Restrições e Metas Arquiteturais
<p align = "justify">O Missão Nascente tem como o objetivo promover a interação dos visitantes do Jardim Botânico de Brasília com o bioma cerrado, especialmente na Trilha da Nascente do Córrego Cabeça de Veado.
* <p align = "justify">Arquitetura de _software_ no modelo _MVC_, _(Model-View-Controller)_, sendo este um padrão que facilita a atualização de aspectos da interface, com a utilização da camada externa _DAO_ para organizar as operações de banco de dados;
* <p align = "justify">Aplicativo desenvolvido na linguagem _Java_, utilizando a versão 1.8.0-101 do _kit_ de desenvolvimento _(JDK)_ e o _kit_ de desenvolvimento específico para o sistema _mobile_ _Android_ , além de _XML_ como linguagem de marcação;
* <p align = "justify">O uso de um banco de dados relacional, o _SQLite_.

<p align = "justify">Aspectos importantes do sistema:
* <p align = "justify">Compactar ao máximo a quantidade de informações locais no aparelho do usuário;
* <p align = "justify">Oferecer uma interface agradável, intuitiva e minimalista;
* <p align = "justify">Manter o código organizado e bem estruturado, de modo a integrar as funções para que a manutenção aconteça de forma independente e imperceptível ao usuário;
* <p align = "justify">Otimizar o uso da bateria para funcionamento contínuo de aproximadamente duas horas, para que a aplicação trabalhe de forma plena durante toda a Trilha da Nascente do Córrego Cabeça de Veado

<br>
### 4. Visão de Casos de Uso
####4.1 Atores
<p align ="justify">Explorador: Referente aos visitantes do JBB que exploram a área e realizam a Trilha da Nascente do Córrego Cabeça de Veado. Este ator tem o poder de realizar a maior parte dos casos de uso do aplicativo, podendo registrar os elementos da trilha, fotografar momentos interessantes, realizar o Modo Aventura entre outras funções.
####4.2 Diagrama de casos de uso
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/imagens/UseCase.jpg)

####4.3 Descrição dos Casos de uso
A seguir são apresentadas as descrições dos casos de uso:
* **UC01 - Manter Usuário**
<p align = "justify">Este caso de uso permite ao usuário cadastrar-se, editar seus dados, consultá-los e remover seu cadastro.
* **UC02 - Realizar _Login_**
<p align = "justify">Este caso de uso permite ao usuário realizar o _login_ no sistema.
* **UC03 - Acessar Almanaque**
<p align = "justify">Este caso de uso permite ao usuário acessar seu almanaque, que irá conter todos os seus elementos registrados até o momento.
* **UC04 - Acessar Elemento**
<p align = "justify">Este caso de uso permite ao usuário acessar um elemento registrado específico, podendo assim ler suas informações.
* **UC05 - Registrar Elemento**
<p align = "justify">Este caso de uso permite ao usuário registrar um elemento da Trilha da Nascente do Córrego Cabeça de Veado.
* **UC06 - Realizar Aventura**
<p align = "justify">Este caso de uso permite ao usuário iniciar o percurso da Trilha da Nascente do Córrego Cabeça de Veado, guiado por professores virtuais.
* **UC07 - Acessar _Ranking_**
<p align = "justify">Este caso de uso permite ao usuário visualizar o _ranking_ de pontuação, baseado  na quantidade de elementos registrados.
* **UC08 - Acessar Conquistas**
<p align = "justify">Este caso de uso permite ao usuário visualizar as conquistas adquiridas.
* **UC09 - Realizar Tutorial**
<p align = "justify">Este caso de uso permite ao usuário visualizar o tutorial de utilização do aplicativo.
* **UC10 - Responder Questões**
<p align = "justify">Este caso de uso permite ao usuário responder questões para ganhar energia.
* **UC11 - Fotografar Elemento**
<p align = "justify">Este caso de uso permite ao usuário fotografar elementos após o registro.
* **UC12  - Visualizar Notificação**
<p align = "justify">Este caso de uso permite ao usuário visualizar notificações emitidas quando algum evento relevante acontece.

<br>
### 5. Visão Lógica

<p align = "justify">O aplicativo é feito sob a luz da lógica _MVC_ com leves adaptações funcionais, logo terá uma distribuição padrão em 4 pacotes: _DAO (Data Access Object), Model, Controller_ e _View_. Na _Model_ são definidas as estruturas de dados das entidades do sistema em forma de classes, como: explorador (usuário), questões a serem respondidas, elementos da trilha e conquistas, de modo que ocorre uma abstração do mundo real para que os dados armazenados possam condizer da melhor forma possível com o que esperado de situações reais.
<p align = "justify">Para que o usuário possa interagir com as funcionalidades da aplicação, como: registrar um elemento da trilha, acessar informações sobre os elementos adquiridos e visualizar notificações e conquistas, o pacote _View_ se apresenta para essa função, de modo que armazenará as classes que tornam a interação do usuário com o _software_ possível.
<p align = "justify">Contudo, a _View_ e a _Model_ jamais devem conversar diretamente entre si, de modo que a lógica por trás das funcionalidades mostradas nas interfaces e as transferências de dados e estruturas da _Model_ para a _View_ são realizadas pelo pacote _Controller_.
<p align = "justify">Para realizar a comunicação entre a aplicação e o banco de dados são utilizadas as classes do pacote _DAO_, que se comunica somente com a _Controller_, buscando e escrevendo dados sobre o usuário ou elemento da aplicação, por exemplo, no banco de dados.

#### 5.1 Diagrama de Pacotes
As relações entre os pacotes podem ser observadas mais claramente na imagem abaixo.
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-MissaoNascente/imagens/PackageDiagram2.png)

[Clique aqui para ampliar a visualização](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-MissaoNascente/imagens/PackageDiagram2.png)

#### 5.2 Diagrama de Classes

<p align = "justify">No diagrama que segue abaixo, estão representados os pacotes citados acima, de modo que pode-se contemplar as classes de cada um deles. No pacote _View_, estão as classes correspondentes as _Activities_ e aos arquivos _XML_, que são os responsáveis por apresentar ao usuário dados da melhor forma possível e receber informações enviadas por ele, realizando, assim, a interação com o explorador, como: o toque em um botão, o preenchimento de algum campo de texto, o ato de arrastar o dedo na tela para alguma direção, entre outros. No pacote _Model_, estão as classes de abstração dos dados e será onde ocorrerão as validações das entradas e saídas de dados. No Pacote _DAO_, classes permitem que tais dados sejam escritos e resgatados do banco de dados quando necessário, ao passo que o pacote _Controller_ possui as classes que realizam a lógica de manipulação de dados para que as comunicações entre as classes da _View_ sejam eficientes para com as classes dos outros pacotes sem se conectarem diretamente.


##### _DAO_
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-MissaoNascente/imagens/dao.png)

[Clique aqui para ampliar a visualização](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/imagens/dao.png)

##### _Model_
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-MissaoNascente/imagens/model.png)

[Clique aqui para ampliar a visualização](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/imagens/model.png)

##### _Controller_
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-MissaoNascente/imagens/controller.png)

[Clique aqui para ampliar a visualização](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/imagens/controller.png)

##### _View_
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-MissaoNascente/imagens/view.png)

[Clique aqui para ampliar a visualização](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/imagens/view.png)

#### 5.3 Banco de Dados
<p align ="justify">Devido as restrições que o aplicativo tem em relação a Internet, o projeto conta com dois bancos de dados. O primeiro é *offline* e guarda os atributos dos livros, elementos, conquistas e questões, assim o usuário consegue realizar as ações do jogo enquanto percorre a trilha, já que a vegetação excessiva no local interfere no sinal de qualquer rede sem fio. O segundo banco é *online* e armazena os dados cadastrais do usuário,informações dos elementos, questões e armazena o progresso do explorador.Por esse motivo, para se cadastrar, fazer *login* pela primeira vez, editar dados e deletar a própria conta é necessário ter conexão com a Internet.

#####5.3.1 DER
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/imagens/DER2.jpg)

#####5.3.2 Modelo Lógico
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/imagens/ModeloLogico2.png)

<br>
### 6. Tamanho e Desempenho
<p align ="justify">O tamanho da aplicação está condicionado a ser muito grande, por conta da quantidade de imagens que serão gravadas no decorrer do modo explorador e da aventura. Outro fator a ser considerado é o uso da bateria, já que a trilha a ser explorada possui cerca de 2 horas de duração e o Missão Nascente deve estar funcionando durante todo o tempo. É importante ressaltar o fato de que o desempenho real do aplicativo está diretamente ligado as condições dos _QR Codes_ instalados nas posições estratégicas da trilha, assim como as condições do ambiente no momento do registro.

<br>
### 7. Qualidade  
<p align ="justify"> A arquitetura utilizada no Missão Nascente permite uma maior consistência do sistema. O *MVC* possibilita a melhor visualização de onde cada aspecto do produto esta localizado, além de facilitar a rastreabilidade dos casos de uso.  
O uso de padrões da linguagem Java permite uma melhor leitura e interpretação do código-fonte. A utilização de um banco de dados interno possibilita ainda, que o aplicativo não necessite de uma conexão com rede ativa para ser utilizado continuamente, sendo esta necessária apenas no primeiro acesso.
