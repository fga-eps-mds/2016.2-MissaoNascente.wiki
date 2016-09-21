### Histórico de Revisões

|    Data    |  Versão  |          Descrição          |     Autor     |
|:----------:|:--------:|:---------------------------:|:-------------:|
| 01/09/2016 |   1.0    |      Início do documento    |  Roger Lenke  |
| 01/09/2016 |   2.0    |    Adicionando Usabilidade  |  João Paulo Nunes Soares|
| 01/09/2016 |   3.0    |    Adicionando Suportabilidade  |  Ronyell Henrique |
| 01/09/2016 |   4.0    |    Adicionando Restrições de Design  |  Allan Jefrey |
| 01/09/2016 |   5.0    |   Adicionando Interfaces  |  Hugo Alves |
| 01/09/2016 | 6.0 | Adicionando Requisitos de Licenciamento | Roger Lenke |
| 01/09/2016 | 7.0 | Adicionando Introdução | Igor Gabriel |
| 21/09/2016 | 8.0 | Atualização dos Requisitos de Licenciamento | João Paulo Nunes Soares |

----
[1. Introdução](#1-introdução)  
[2. Usabilidade](#2-usabilidade)  
[3. Suportabilidade](#3-suportabilidade)  
[4. Restrições de Design](#4-restrições-de-design)  
[5. Interfaces](#5-interfaces)  
[6. Requisitos de Licenciamento](#6-funcionalidade)  


--------

### 1. Introdução
####1.1. Finalidade
<p align ="justify">A finalidade deste documento é listar os requisitos do Missão Nascente que não estão explicitamente expostos no Documento de Arquitetura ou no Documento de Especificação de Casos de Uso.

####1.2. Escopo

<p align ="justify">Os requisitos não funcionais aqui descritos são referentes ao Missão Nascente, no qual tem como objetivo aumentar a interação dos visitantes da Trilha da Nascente do Córrego Cabeça de Veado com o ambiente ao seu redor, promovendo a transmissão de conhecimento sobre o cerrado e competição saudável entre os usuários.

####1.3. Definições, Acrônimos e Abreviações
 * <p align ="justify">**Almanaque**: Palavra utilizada para se referir a coleção de elementos registrados pelo usuário.
 * <p align ="justify">**JBB**: Sigla para Jardim Botânico de Brasília.
 * <p align ="justify">**Elemento**: Localizações, plantas, rios, animais, objetos específicos, entre outros.
 * <p align ="justify">**_QR Code_**: É uma imagem em forma de código que significa _Quick Response Code_. 
 * <p align ="justify">**Explorador**: Visitante do Jardim Botânico de Brasília que irá visitar a Trilha da Nascente do Córrego Cabeça de Veado.

####1.4. Referências
* <p align ="justify">Documento de visão
* <p align ="justify">Especificação de casos de uso

####1.5 Visão Geral
<p align ="justify">O documento de Especificação Suplementar está dividido da seguinte maneira: em cada secção são apresentados os aspectos de usabilidade, confiabilidade e suportabilidade, assim como os requisitos relacionados à cada um e sua descrição.

<br>
### 2. Usabilidade

####2.1 Mensagens de Erro

<p align = "justify"> Se o explorador tentar realizar uma ação inválida ou falha, o sistema deverá exibir mensagens de erro com conteúdo suficiente para ajudá-lo a contornar o problema.

####2.2 Facilidade de Uso

<p align = "justify"> O aplicativo será intuitivo o suficiente para que possa ser utilizado sem nenhum tipo de treinamento especial. A interatividade da aplicação permite uma integração entre o tecnológico - celular - e o natural - elementos da trilha, de modo que o usuário possa usufruir e transitar facilmente entre esses dois extremos.  

<br>
### 3. Suportabilidade
#### 3.1 Suportabilidade para _Android_

<p align = "justify">A aplicação deverá ser suportada pela versão do sistema operacional _Android_ 4.4 _(KitKat)_, ou versões superiores.

#### 3.2. Suportabilidade para uso _offline_

<p align = "justify">A aplicação terá boa parte de suas funcionalidades disponível de forma _offline_,  pelo fato das más condições de conectividade com a _internet_ na região do JBB. Isto possibilita ao explorador uma experiência sem preocupações com a conexão. A conexão com a rede será necessária apenas para criação da conta, realização de _login_ e atualização do perfil do usuário.

<br>
### 4. Restrições de Design
#### 4.1 Compatibilidade

<p align = "justify">O _design_ do aplicativo deve ser feito de forma que seja compatível com o sistema operacional mínimo definido no documento de arquitetura.

#### 4.2. Aparência Geral

<p align = "justify">A aplicação deve possuir um _design_ sucinto e agradável, de modo que o explorador possa aproveitar tanto a rapidez das trocas de interface, como as experiências do ambiente que o cerca.

#### 4.3. Economia de Recursos

<p align = "justify">É de extrema importância que o _software_ tenha um _design_ que permita a utilização otimizada da bateria do dispositivo, devido, principalmente, ao tamanho e duração da trilha a ser percorrida, que é onde o aplicativo tem maior participação. Da mesma forma, o _design_ deve ser feito de modo que ocupe o menor espaço possível para melhor aproveitamento em outras funções da aplicação.

<br>
### 5. Interfaces

#### 5.1 Interfaces do usuário
* Tela de registro
* Tela de configurações
* Tela de *login*
* Menu Principal
* Tela do Almanaque
* Tela do Elemeno
* Tela de leitura de *QR Code*

#### 5.2 Interfaces de *hardware*
* Smartphone
* Tablet

#### 5.3 Interfaces de *software*
* Sistema *Android* 4.4(*Kit-Kat*) ou superior
* *Android Studio*

<br>
### 6. Requisitos de Licenciamento
<p align = "justify">Este programa é um  _software_ livre : você pode redistribuí-lo e / ou modificá-lo sob os termos da _GNU General Public License_ conforme publicada pela _Free Software Foundation_ , tanto a versão 3 da licença ou qualquer versão posterior.
<p align = "justify">A funcionalidade do Missão Nascente é garantida apenas para os exploradores, sendo a exploração reduzida a área do Jardim Botânico de Brasília. O uso deste para outros fins não é assegurado pelos desenvolvedores.
