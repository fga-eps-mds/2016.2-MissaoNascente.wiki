**Número da _Sprint_**: 3

**Data de Início**: 23/10/2016

**Data de Término**: 29/10/2016

**Duração**: Uma semana

**Pontos Planejados**: 23

**Pontos Adicionados**: 0

**Pontos Totais**: 23

-------
[1. Papéis](#1-papéis)

[2. Pareamento](#2-pareamento)

[3. Agenda de pareamento](#3-agenda-de-pareamento)

[4. Histórias da _Sprint_](#4-histórias-da-sprint)

[5. Mudanças](#5-mudanças)

* [5.1 _Test Driven Development_](#51-test-driven-development)

* [5.1 Métricas](#52-métricas)

-------

## 1. Papéis

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/papeis3.png)

## 2. Pareamento

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/quadropareamento3.png)

## 3. Agenda de Pareamento

A agenda de pareamento foi realizada no planejamento da _sprint_ para organizar os encontros das duplas e estabelecer data para as entregas da histórias. A agenda de pareamento da _sprint_ 3 encontra-se abaixo.

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/agendapareamento3.png)

## 4. Histórias da _Sprint_

**TS08** - Eu, como desenvolvedor, desejo pegar os elementos do banco de dados remoto para sincronizar com os elementos locais. 

#### **_Tasks_**

- [ ] Fazer _download_ dos elementos do banco remoto ao registrar um explorador.

- [ ] Verificar se existem elementos na tabela local antes de fazer _download_ dos elementos do banco remoto.

- [ ] Criar tabela de atualização.

- [ ] Verificar se existe atualização na tabela remota de elementos.

- [ ] Sincronizar os elementos do explorador entre o banco local e o remoto.

**Pontos:** 8

**Responsáveis:** Roger Lenke e João Paulo

------

**TS09** - Eu, como desenvolvedor, desejo construir um mecanismo de _upload_ de questões para gerenciar as questões do banco do aplicativo.

#### **_Tasks_**   

- [ ] Criar tabela de questões no banco remoto

- [ ] Fazer _parser_ de questões

- [ ] Estabelecer conexões com banco remoto

**Pontos:** 5

**Responsáveis:** Hugo Alves e Mateus Manuel

------

**US08** - Eu, como explorador, desejo recuperar a minha energia para capturar novos elementos.

#### **_Tasks_**

- [ ] Criar no elemento campo de sinalização e valor de recuperação da energia.

- [ ] Verificar se ponto de parada já foi registrado há um período de tempo.

#### **Critérios de Aceitação**

- [ ] O explorador é capaz de recarregar sua energia em pontos específicos.

- [ ] O explorador é incapaz de recarregar sua energia no mesmo ponto em um curto período de tempo.

**Pontos:** 2

**Responsáveis:** Igor Gabriel e Allan Jefrey

------

**US09** - Eu, como explorador, desejo ser notificado para saber que um novo período começou.

#### **_Tasks_**   

- [ ] Criar sistema de notificações.

- [ ] Criar tabela de notificações.

- [ ] Enviar notificação ao explorador quando mudar de período no jogo.

#### **Critérios de Aceitação**

- [ ] O explorador deve ser notificado a cada mudança de período.

**Pontos:** 8

**Responsáveis:** Ronyell Henrique e Sabryna Sousa

## 5. Mudanças

A medida de cobrar uma agenda de pareamento para a _sprint_ acabou surgindo efeito, como mostra o _burndown_ passado, e por isso, a partir dessa _sprint_ ele já faz parte do planejamento realizado. Além disso, segue duas alterações realizadas: a utilização de TDD para se programar e a substituição dos valores de referência dos indicadores das métricas estabelecidas. A primeira será realizada de forma experimental para que o time de familiarise com essa prática.

### 5.1 _Test Driven Development_

A prática do _Test Driven Development_ (TDD) será adotada nesta _sprint_. Essa prática propõe o desenvolvimento de testes antes da implementação da funcionalidade proposta de forma que garanta que a funcionalidade implementada posteriormente esteja correta e proporciona ao desenvolvedor uma visão melhor do problema intrínseco à funcionalidade antes da implementação. A ferramenta utilizada para a automatização dos testes é o _JUnit_ que é um _framework_ já utilizado no projeto que automatiza testes na linguagem de programação _Java_.

A imagem abaixo ilustra o processo que será adotado pela equipe nesta _sprint_ para que seja realizado o TDD.

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/tdd.png)

#### **Descrição das atividades do processo**

* **Entender a história**: Essa atividade consiste no entendimento da história proposta aos desenvolvedores. É importante ser conversado entre a dupla de pareamento o que deve ser implementado e como será implementado.

* **Criar testes**: Após a dupla de pareamento estar ciente de como vai ser implementado a história, deve-se criar os testes para esta história, incluindo todos os possíveis casos de teste.

* **Executar os testes**: Consiste na execução dos testes criados pela dupla de pareamento.

* **Validar com o _Product Owner_**: Deve ser mostrado ao _Product Owner_ os testes produzidos de forma à garantir que não esteja faltando nenhum caso de teste envolvido na história.

* **Implementar a história**: Após validado com o _Product Owner_, a dupla de pareamento deve implementar a história para que os testes passem.

* **Refatorar o código**: Caso seja necessário, a dupla de pareamento deve refatorar o código produzido de forma a garantir a qualidade e integridade do código.

* **Validar a história finalizada com o _Product Owner_**: Após todo o processo, quando a dupla de pareamento estiver finalizado todo o processo da construção e validação da história. Deve ser apresentado ao _Product Owner_ para que seja validado e aceito no repositório. Caso não seja validado, a dupla de pareamento deve iniciar o processo de TDD novamente.

### 5.2 Métricas

Estes valores de referências possuem como base o TCC (Trabalho de Conclusão de Curso) de um ex-Aluno da universidade cujo tema é o Estudo de métricas de código fonte no sistema _Android_ e seus aplicativos. Os valores de referência apresentados no TCC são mais próximos da realidade de aplicações desenvolvidas em _Android_ do que os valores de referências utilizados no projeto anteriormente que tinham como base _softwares_ desenvolvidos em Java. Devido a isso, os valores apresentados abaixo vão começar a ser adotados para a análise das métricas. 

<table>
  <tr>
    <th>Métrica</th>
    <th>Código</th>
    <th>Descrição</th>
    <th>Indicadores<br></th>
  </tr>
  <tr>
    <td rowspan="4">Afferent Connections per Class (Conexões aferentes de uma classe)</td>
    <td rowspan="4">acc</td>
    <td rowspan="4">ACC mede o nível de acoplamento de uma classe através do número de outras classes que fazem referência a ela, por meio da utilização de algum método ou atributo</td>
    <td>Muito Frequente [0.0, 3.0[</td>
  </tr>
  <tr>
    <td>Frequente[3.0, 12.0[</td>
  </tr>
  <tr>
    <td>Pouco Frequente[12.0, 26.0[</td>
  </tr>
  <tr>
    <td>Não Frequente[26.0, INF]<br></td>
  </tr>
  <tr>
    <td rowspan="4">Average Cyclomatic Complexity per Method (Média de complexidade ciclomática por método)</td>
    <td rowspan="4">accm</td>
    <td rowspan="4">Complexidade ciclomática nada mais é do que o número de caminhos, independentes que um <i>software</i> pode seguir em sua execução, calculado a,partir da representação em grafo das estruturas de controle</td>
    <td>Muito Frequente[0.0, 2.0[</td>
  </tr>
  <tr>
    <td>Frequente[2.0, 4.0[</td>
  </tr>
  <tr>
    <td>Pouco Frequente[4.0, 6.0[</td>
  </tr>
  <tr>
    <td>Não Frequente[6.0, INF[</td>
  </tr>
  <tr>
    <td rowspan="4">Average Method Lines of Code (Média de linhas de código por método)</td>
    <td rowspan="4">amloc</td>
    <td rowspan="4">AMLOC representa a média do número de linhas dos métodos de uma classe</td>
    <td>Muito Frequente [0.0, 14.0[</td>
  </tr>
  <tr>
    <td>Frequente[14.0, 31.0[</td>
  </tr>
  <tr>
    <td>Pouco Frequente[31.0, 55.0[</td>
  </tr>
  <tr>
    <td>Não Frequente[55.0, INF[<br></td>
  </tr>
  <tr>
    <td rowspan="4">Depth of Inheritance Tree (Profundidade na árvore de herança)</td>
    <td rowspan="4">dit<br></td>
    <td rowspan="4">DIT é uma métrica que mede a profundidade que uma classe se encontra na árvore de herança, e caso haja herança múltipla, DIT mede a distância máxima até o nó raiz da árvore de herança</td>
    <td>Muito Frequente[0.0, 1.0[</td>
  </tr>
  <tr>
    <td>Frequente[1.0, 2.0[</td>
  </tr>
  <tr>
    <td>Pouco Frequente[2.0, 4.0[</td>
  </tr>
  <tr>
    <td>Não Frequente[4.0, INF[</td>
  </tr>
  <tr>
    <td rowspan="4">Number of Methods (Número de métodos)</td>
    <td rowspan="4">nom</td>
    <td rowspan="4">NOM é uma métrica de tamanho que conta o número de métodos de uma classe</td>
    <td>Muito Frequente[0.0, 10.0[</td>
  </tr>
  <tr>
    <td>Frequente[10.0, 17.0[</td>
  </tr>
  <tr>
    <td>Pouco Frequente[17.0, 27.0[</td>
  </tr>
  <tr>
    <td>Não Frequente[27.0, INF[</td>
  </tr>
</table>
