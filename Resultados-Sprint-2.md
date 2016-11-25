------
[1. Indicadores de Qualidade do Processo](#1-indicadores-de-qualidade-do-processo)

* [1.1 Fechamento da _Sprint_](#11-fechamento-da-sprint)

* [1.2 _Burndown_](#12-burndown)

* [1.3 _Velocity_](#13-velocity)

* [1.4 Retrospectiva](#14-retrospectiva)

* [1.5 Quadro de Conhecimento](#15-quadro-de-conhecimento)

* [1.6 Análise do _Scrum Master_](#16-análise-do-scrum-master)

* [1.7 Análise do _Product Owner_](#17-análise-do-product-owner)

[2. Indicadores de Qualidade do Código](#2-indicadores-de-qualidade-do-código)

* [2.1 Métricas](#21-métricas)

* [2.2 Análise do _Scrum Master_](#22-análise-do-scrum-master)

[3. EVM](#3-evm)

* [3.1 Análise do _Scrum Master_](#31-análise-do-scrum-master)

------

## 1. Indicadores de Qualidade do Processo

### 1.1 Fechamento da _Sprint_

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/status2.png)

**Pontos Concluídos:** 16

### 1.2 _Burndown_

![Burndown](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/burndown2.png)

### 1.3 _Velocity_

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/velocity2.png)

### 1.4 Retrospectiva

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/retrospectiva2.png)

### 1.5 Quadro de Conhecimento

![Conhecimento](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/conhecimento2.png)

### 1.6 Análise do _Scrum Master_

<p align = "justify">**Análise do _Scrum Master_**: Nessa _sprint_, iniciou-se a implementação da funcionalidade de atribuição de energia ao usuário. Essa lógica pretende mitigar o registro indiscriminado de elementos pelo usuário, reduzindo o número de registros possíveis em um determinado tempo. Grande parte dessa funcionalidade foi implementada, restando apenas a lógica de elementos que fazem o usuário ganhar energia extra, que será implementada em _sprints_ futuras. Além disso, foi implementado o _ranking_, que ordena os usuários de acordo com os pontos obtidos no jogo. O _ranking_ mostra as dez primeiras posições e a posição atual do usuário logado. A quarta história foi a de atribuição de pontos ao usuário. Implementada na _sprint_ passada, agora a funcionalidade de registrar elemento soma pontos ao usuário no primeiro registro de um elemento. As histórias foram implementadas com sucesso e relativa facilidade devido ao baixo grau de complexidade delas e a implementação consciente das _sprints_ passadas que permitiu que funcionalidades pudessem ser expandidas com facilidade.

<p align = "justify">**Análise do _Scrum Master_**: Esse é o primeiro _burndown_ considerado aceitável até o fechamento dessa _sprint_. A maior parte dos problemas relacionados ao _burndown_ era devido a pareamentos perto do final da _sprint_ e demora no _merge_. Nessa _sprint_, foi exigida uma agenda de pareamento das duplas, indicando dias e horários que iriam parear e previsão de término. O cumprimento da agenda era avaliado em cada reunião diária. Tal agendamento, somado à baixa complexidade das histórias, foi responsável por um _burndown_ que indica trabalho contínuo. 

<p align = "justify">**Análise do _Scrum Master_**: O _velocity_ caiu em relação à _sprint_ passada. Isso aconteceu devido à diminuição de pontos planejados para a _sprint_ (16 pontos, o menor valor até agora). Tal diminuição resultou na primeira _sprint_ em que os pontos planejados foram iguais aos pontos concluídos, sem atrasos ou dívidas técnicas. Diante de um _velocity_ médio de 25 pontos e uma visão geral da equipe de que podemos fazer mais que 16 pontos, a previsão é de que a próxima _sprint_ aumente o número de pontos planejados.

<p align = "justify">**Análise do _Scrum Master_**: Essa _sprint_ foi previsivelmente tranquila. Ela foi marcada pela organização da equipe. O _burndown_ melhorou, as histórias foram implementadas sem maiores dificuldades e a equipe, no geral, ganhou mais confiança em relação às tecnologias usadas no projeto. Os desafios atuais consistem na falta de testes significativos - os testes de aceitação estão travados devido ao uso da câmera, efeito que a equipe não conseguiu emular no Espresso - e dificuldade de uso do banco de dados _online_, tecnologia que poucos na equipe tem familiaridade. Outro ponto de desafio é a interdependência entre as histórias, que acaba deixando uma dupla de pareamento dependente da outra. Esforços serão alocados para evitar tal situação, designando histórias dependentes para uma mesma dupla, atitude que também visa melhorar o _burndown_, pois incentiva a dupla a entregar a história que tem dependente antes, para depois implementar a história dependente.

<p align = "justify">**Análise do _Scrum Master_**: O quadro de conhecimento teve pouca evolução, devido ao pouco desafio oferecido pelas histórias da _sprint_. A maioria das tecnologias possui um nível aceitável de domínio, variando entre regular e ótimo. As exceções são as tecnologias de teste (Espresso e JUnit), que ainda não são dominadas pela maior parte da equipe. Isso se deve à falta de testes significativos, que justifiquem o uso de testes e criem uma cultura de testes na equipe. Nas próximas _sprints_ haverá um maior foco em testes, com esforços alocados para tornar a execução dos testes mais fácil e rápida, incentivando os desenvolvedores a rodá-los com mais frequência.

### 1.7 Análise do _Product Owner_

<p align = "justify">Nesta _sprint_ a equipe teve uma melhor organização, entregando as histórias no decorrer da semana e não nos últimos dias como estava ocorrendo anteriormente. Mas entre os pontos negativos, ainda existem algumas falhas nos testes, devido ao problema em implementar testes de aceitação posteriores ao uso da câmera, mas que foram consideradas histórias aceitas por não se ter até então uma solução para isto.

<p align = "justify">Vale ressaltar que foram feitas importantes implementações para deixar o aplicativo mais lúdico, como o _ranking_, a pontuação ao registrar um elemento e a barra de energia. Com isso, o aplicativo encontra-se em uma versão mais próxima do que a cliente solicitou, tendo funcionalidades que despertem o interesse do explorador para utilizá-lo. 

## 2. Indicadores de Qualidade do Código

### 2.1 Métricas

####_Model_
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/model2metric.png)

####_Controller_
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/controller2metric.png)

####_View_
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/view2metric.png)

####_DAO_
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/dao2metric.png)

### 2.2 Análise do _Scrum Master_

<p align = "justify">**Análise do _Scrum Master_**: As métricas estão quase aceitáveis. Os maiores problemas residem nas classes relacionadas ao _login_. Sendo o _login_ uma funcionalidade implementada na primeira _release_, tais métricas indicam que o código já pronto não está sendo constantemente refatorado, principalmente a funcionalidade de _login_, que já está concluída e não tem previsão de ser expandida. As métricas de complexidade ciclomática dos métodos (**accm**) e nível de herança (**dit**) estão com níveis considerados ótimos em todas as classes, o que pode indicar que elas não estão sendo significativas para a equipe, pois não indicam problemas em classes específicas. Classes da DAO têm suas métricas com valores menos aceitáveis do que as outras classes do aplicativo, mas isso é devido à complexidade natural do banco de dados. Além da DAO, o número de métodos (**nom**) das _controllers_ também possui um valor bom e não ótimo, isso porque as _controllers_ possuem mais métodos do que classes como as _models_ e _views_. Em relação ao número médio de linhas por método (**amloc**), as classes com o pior desempenho são as de _request_, isso ocorre pois estão relacionadas ao banco de dados, tanto local quanto _online_, a parte do aplicativo que a equipe considera mais complexa.

## 3. EVM

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/sprint2.png)

#### Gráficos

![pvacev2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/pvacev2.png)

![cvsv2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/cvsv2.png)

![cpispi2](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/cpispi2.png)

### 3.1 Análise do _Scrum Master_