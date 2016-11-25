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

[3. EVM](#3-EVM)

* [3.1 Análise do _Scrum Master_](#31-análise-do-scrum-master)

------

## 1. Indicadores de Qualidade do Processo

### 1.1 Fechamento da _Sprint_

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/status1.png)

**Pontos Concluídos:** 24

### 1.2 _Burndown_

![Burndown](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/burndown1.png)

### 1.3 _Velocity_

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/velocity1.png)

### 1.4 Retrospectiva

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/retrospectiva1.png)

### 1.5 Quadro de Conhecimento

![Conhecimento](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/conhecimento1.png)

### 1.6 Análise do _Scrum Master_

<p align = "justify">Nesta _sprint_ a equipe ainda demonstrou dificuldades com metodologia, no que se refere as práticas adotadas e no entendimento dos papéis de cada um no ágil. Os testes, as histórias dependentes, dificuldades na implementação, falha na integração contínua e os _merges_ de última hora foram outros fatores negativos que refletiram na _sprint_, principalmente no atraso das entregas, o que pode ser observado no _burndown_. Apesar das duplas de pareamento estarem desenvolvendo na maioria dos dias da semana ou diariamente, todas as histórias só foram concluídas no último dia justamente pelas dificuldades em implementar os testes de _controller_ e testes de aceitação, sendo a dificuldade maior em encontrar uma solução para fazer testes de aceitação a partir do momento em que a câmera é utilizada, o que consequentemente afetou os testes das funcionalidades posteriores ao uso da câmera implementadas nesta _sprint_, justificando desta maneira os atrasos nas entregas.

<p align = "justify">Com as mudanças adotadas nesta _sprint_ em relação a diminuição dos pontos, foi possível concluir todas as histórias. Sendo que uma destas histórias teve parte implementada na _sprint_ 0, e que não foi concluída devido dificuldades técnicas encontradas ao estabelecer conexão com o banco remoto e a critérios de aceitação estabelecidos pelo _Product Owner_, mas que foram sanados na _sprint_ atual. Esta diminuição dos pontos impactou diretamente no _velocity_, o qual estava em 34 pontos e diminuiu para 29 pontos. Quanto ao quadro de conhecimento, a equipe teve progresso um progresso positivo, demonstrando assim uma boa disseminação de conhecimento através do pareamento e estudos.

### 1.7 Análise do _Product Owner_

<p align = "justify">Nesta _sprint_ foram adicionados novas funcionalidades à aplicação perceptíveis aos usuários relacionadas ao processo de registro de um elemento por um usuário. A implementação da estrutura de um banco de dados acessível de forma remota foi concluída nesta _sprint_, todas as futuras implementações relacionadas de alguma forma com algum dado da aplicação utilizará esta estrutura. A única história técnica implementada tem o objetivo de possibilitar a atualização dos elementos no banco de dados remoto de forma automatizada facilitando o gerenciamento dos dados caso haja alguma atualização e foi implementada separadamente da aplicação. Os pontos negativos da retrospectiva refletem a adaptação à nova metodologia adotada no projeto. Devido a pequena duração da _sprint_, as histórias dependentes são prejudicadas e impossibilitadas de serem implementadas continuamente durante a _sprint_. Apesar dos obstáculos referentes à adaptação, a equipe foi capaz de entregar tudo o que foi planejado.

## 2. Indicadores de Qualidade do Código

### 2.1 Métricas

#### _DAO_
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/metricasDAO1.png)

#### _Model_
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/metricasmodel1.png)

#### _Controller_
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/metricascontroller1.png)

#### _View_
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/metricasview1.png)

### 2.2 Análise do _Scrum Master_

<p align = "justify">As métricas relacionadas a complexidade ciclomática (accm) e a profundidade na árvore de herança(dit) permaneceram boas em todas as classes desta _sprint_. As métricas mais alarmantes foram as relacionadas ao acoplamento, principalmente nas _models_, mas isto ocorreu pelo fato de termos duas classes base para a construção do aplicativo, _Explorer_ e _Element_, que são chamadas diversas vezes em funcionalidades que dependem delas. 
<p align = "justify">Analisando de forma geral, as _views_ e as _controllers_ tiveram bons resultados, com exceção da _LoginController_. A DAO e a _model_ apresentaram resultados não tão bons, mas que são justificáveis pela complexidade do banco de dados e por estas classes bases do aplicativo.

## 3. EVM

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/sprint1.png)

#### Gráficos

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/pvacev1.png)

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/cvsv1.png)

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/cpispi1.png)

### 3.1 Análise do _Scrum Master_

<p align = "justify">Essa _sprint_ foi bem positiva nos custos devido a dois fatores principais: o valor agregado ultrapassou o real devido a uma dívida técnica que foi concluída, e ao final da _sprint_ o valor agregado, custo real e valor planejado se igualaram. 
<p align = "justify">Quanto aos índices de variação, eles foram o oposto em relação a _sprint_ anterior, enquanto na _sprint_ anterior possuía índices de variação negativo, nesta eles foram positivos. Os índices de desempenho tiveram o mesmo impacto, eles foram de aproximadamente 0,8 para 1,2 devido ao valor agregado da _sprint_. 