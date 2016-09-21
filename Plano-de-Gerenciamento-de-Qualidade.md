### Histórico de Revisões

| Data      | Versão | Descrição     | Autor   |
|:---------:|:------:|:-------------:|:-------:|
|07/09/2016 |  1.0   | Introdução e Processo de Qualidade | Sabryna Sousa |
|07/09/2016 |  2.0   | Frequência de análise,  ferramentas e métricas | Mateus Manuel |
|20/09/2016 |  3.0   | Atualizando a ferramenta de coleta de métricas | Mateus Manuel |
|20/09/2016 |  4.0   | Revisão | Sabryna Sousa |

-----

[1. Introdução](#1-introdução)  

[2. Processo de qualidade](#2-processo-de-qualidade)

* [2.1 Qualidade dos artefatos](#21-qualidade-dos-artefatos)
* [2.1 Qualidade do código](#21-qualidade-dos-artefatos)

[3. Frequência da análise de qualidade](#3-frequência-da-análise-de-qualidade)

[4. Ferramentas](#4-ferramentas)

[5. Métricas](#5-métricas)

[6. Referências Bibliográficas](#6-referências-bibliográficas)

-----

### 1. Introdução

Segundo o PMBOK, o gerenciamento de qualidade tem como objetivo conduzir um projeto de maneira que seja satisfeito às necessidades para a quais foi concebido. Assim sendo, a qualidade de um projeto é um fator primordial e por isso deve ser contínua. Logo, este documento tem por objetivo descrever o planejamento e gerenciamento de qualidade que irá ocorrer durante a execução do Missão Nascente.

### 2. Processo de qualidade

Para o presente projeto, a qualidade foi centrada em dois principais pilares: artefatos e o produto. Abaixo é definido o processo para cada um, demonstrando como é feito o acompanhamento de ambos para que se tenha a acurácia desejada.  

#### 2.1 Qualidade dos artefatos

Para garantir qualidade dos artefatos produzidos durante o projeto, foram definidas a seguintes atividades:

![artefatos](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/imagens/Qualidade.png)

**Produzir Artefatos:** Esta atividade consiste na elaboração dos Planos de Gerenciamento, feitos pela equipe de gestão, bem como, Documento de Visão, Documento de Arquitetura e os demais artefatos do RUP elaborados pela equipe de desenvolvimento. Para que ambos artefatos sejam coerentes, eles devem ser baseados em modelos definidos pela IBM, no caso dos artefatos do RUP, e nas sugestões de tópicos do PMBOK, no caso dos planos de gerência.

**Verificar Qualidade:** Esta atividade consiste na revisão dos artefatos produzidos, sendo de responsabilidade da equipe de gerenciamento e dos _coaches_. A revisão é a principal ferramenta que garante a qualidade dos artefatos, pois é feita por pessoas que já o produziram e conseguem nortear possíveis erros.

**Propor Melhorias:** Após a verificação do estado dos artefatos, caso seja necessário, serão feitas propostas de melhorias para o que foi produzido.

#### 2.2 Qualidade do código

A fim de garantir a qualidade no _software_ produzido, foi elaborado o seguinte processo de validação:

![codigo](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/imagens/Medicao.png)

**Realizar Medição**: Esta atividade consiste em coletar as métricas com relação ao código, utilizando uma ferramenta que proporcione a análise estática de como se está evoluindo ou regredindo em qualidade.

**Elaborar Relatório:** Esta atividade consiste em documentar as métricas obtidas para que possa ser observado parâmetros que auxiliem na revisão da qualidade do código.

**Revisar Código:** Esta atividade é de responsabilidade da equipe de gestão e consiste em revisar os códigos produzidos. Como determinado no Plano de Configuração de Software, todos os códigos passarão pela política de aprovação, determinada no respectivo plano.

**Propor Melhorias:** Esta atividade consiste na proposta de melhoria para o código, baseada nas métricas coletadas e no código produzido.

### 3. Frequência da análise de qualidade

A avaliação da qualidade dos artefatos será feita sempre que o documento estiver finalizado, a partir da sinalização de quem o construiu. Por outro lado o código será avaliado ao final da iteração, mas vale ressaltar que a atividade de _“Revisar Código”_, descrita no processo, poderá acontecer antes do final da iteração.

### 4. Ferramentas

A principal ferramenta que vai auxiliar na inspeção da qualidade do código é o [_Analizo_](http://www.analizo.org/), que por sua vez tem como suporte diversas métricas consolidadas no meio da medição de _software_ de qualidade. Além do mais, a escolha do _Analizo_ foi feita pelo fato da facilidade de uso, pois as configurações necessárias para a coleta das métricas são simples.

Entretanto, a utilização de outras ferramentas não estão descartadas, já que qualidade de um bom produto de _software_ não está limitada a um código de qualidade. Por isso, visa-se utilizar as próprias ferramentas de auxílio e _plugins_ da IDE utilizada, no caso, o _Android Studio_, para que seja feita uma análise além do código, analisando questões de linguagem, de execução dos testes que serão desenvolvidos, entre outras questões que melhorem a visão da qualidade no produto.

### 4. Métricas

A escolha das métricas tem como base as que o _Analizo_ disponibiliza para a linguagem _Java_ e também na experiência relatada dos gerentes que as estabelecerem como critério de medição, para garantir a manutenibilidade do código pelos desenvolvedores. Os indicadores foram retirados da ferramenta _Analizo_, ao se observar que são níveis que vão garantir o objetivo estipulado de qualidade de código.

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
    <td>Excelente [0.0, 2.0[</td>
  </tr>
  <tr>
    <td>Bom [2.0, 7.0[</td>
  </tr>
  <tr>
    <td>Regular [7.0, 15.0[</td>
  </tr>
  <tr>
    <td>Alarmante [15.0, INF[<br></td>
  </tr>
  <tr>
    <td rowspan="4">Average Cyclomatic Complexity per Method (Média de complexidade ciclomática por método)</td>
    <td rowspan="4">accm</td>
    <td rowspan="4">Complexidade ciclomática nada mais é do que o número de caminhos, independentes que um <i>software</i> pode seguir em sua execução, calculado a,partir da representação em grafo das estruturas de controle</td>
    <td>Excelente [0.0, 3.0[</td>
  </tr>
  <tr>
    <td>Bom [3.0, 5.0[</td>
  </tr>
  <tr>
    <td>Regular [5.0, 7.0[</td>
  </tr>
  <tr>
    <td>Alarmante [7.0, INF[</td>
  </tr>
  <tr>
    <td rowspan="4">Average Method Lines of Code (Média de linhas de código por método)</td>
    <td rowspan="4">amloc</td>
    <td rowspan="4">AMLOC representa a média do número de linhas dos métodos de uma classe</td>
    <td>Excelente [0.0, 8.0[</td>
  </tr>
  <tr>
    <td>Bom [8.0, 19.0[</td>
  </tr>
  <tr>
    <td>Regular [19.0, 37.0[</td>
  </tr>
  <tr>
    <td>Alarmante[37.0, INF[</td>
  </tr>
  <tr>
    <td rowspan="4">Depth of Inheritance Tree (Profundidade na árvore de herança)</td>
    <td rowspan="4">dit<br></td>
    <td rowspan="4">DIT é uma métrica que mede a profundidade que uma classe se encontra na árvore de herança, e caso haja herança múltipla, DIT mede a distância máxima até o nó raiz da árvore de herança</td>
    <td>Excelente [0.0, 2.0[</td>
  </tr>
  <tr>
    <td>Bom [2.0, 4.0[</td>
  </tr>
  <tr>
    <td>Regular [4.0, 6.0[</td>
  </tr>
  <tr>
    <td>Alarmante [6.0, INF[</td>
  </tr>
  <tr>
    <td rowspan="4">Number of Methods (Número de métodos)</td>
    <td rowspan="4">nom</td>
    <td rowspan="4">NOM é uma métrica de tamanho que conta o número de métodos de uma classe</td>
    <td>Excelente [0.0, 10.0[</td>
  </tr>
  <tr>
    <td>Bom [10.0, 17.0[</td>
  </tr>
  <tr>
    <td>Regular [17.0, 27.0[</td>
  </tr>
  <tr>
    <td>Alarmante [27.0, INF[</td>
  </tr>
</table>

### 6. Referências Bibliográficas

* PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: _Project Management Institute_, 2013.

* JÚNIOR, Marcos Ronaldo Pereira. Estudo de métricas de código fonte no sistema Android e seus aplicativos. Disponível em: https://fga.unb.br/articles/0001/0528/marcos_ronaldo_090124511.pdf. Acesso em 07 de setembro de 2016.
