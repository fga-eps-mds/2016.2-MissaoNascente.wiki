
***
### Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 01/09/2016 | 1.0 | Estrutura de Tópicos | João Vitor Araujo |
| 02/09/2016 | 2.0 | Processos de Gerenciamento de Custo | João Vitor Araujo |
| 06/09/2016 | 3.0 | Processos de Gerenciamento de Custo | João Vitor Araujo |
| 06/09/2016 | 4.0 | Unidades de Medida e Precisão | João Vitor Araujo |
| 06/09/2016 | 5.0 | Procedimentos Organizacionais Associados | João Vitor Araujo |
| 06/09/2016 | 6.0 | Regras de Medição de Desempenho | João Vitor Araujo |


-----

[1. Introdução](#1-introdução)  
[2. Processos de Gerenciamento de Custo](#2-processos-de-gerenciamento-de-custo)  
[3. Unidades de Medida e Precisão](#3-unidades-de-medida-e-precisão)  
[4. Procedimentos Organizacionais Associados](#4-procedimentos-organizacionais-associados)  
[5. Regras de Medição de Desempenho](#5-regras-de-medição-de-desempenho)   
[6. Referências Bibliográficas](#6-referências-bibliográficas)   

------------------------------------

## 1. Introdução

Este documento tem como objetivo apresentar o Plano de Gerenciamento de Custo do desenvolvimento do aplicativo Missão Nascente. Os tópicos abordados nesse plano são os processos de gerenciamento de custo, unidades de medidas e precisão, procedimentos organizacionais associados, regras de medição de desempenho e formatos de relatório.

## 2. Processos de Gerenciamento de Custo

Segundo o [PMBOK](#7-referências-bibliográficas), o gerenciamento de custo de um projeto constitui-se de três processos: Estimar os custos, determinar orçamento e controlar custos. A aplicação de tais processos de gerenciamento de custo no desenvolvimento do aplicativo é descrita abaixo.

### 2.1. Estimar Custos

Os custos serão estimados tendo como base a escopo do projeto, o cronograma e o Plano de Recursos Humanos. Para a estimativa, serão utilizadas a opinião especializada (estimativa baseada na opinião de envolvidos em projetos afins), a estimativa análoga (baseada nos custos de projetos semelhantes anteriores) e a estimativa de três pontos.

A opinião especializada será obtida de gestores e desenvolvedores com experiência em desenvolvimento Android. Nessa estimativa, a consultoria dos _coaches_ será utilizada. A estimativa análoga será obtida por meio da análise de custo de projetos que contenham as seguintes características: desenvolvimento Android, utilização correta do padrão MVC e ser um projeto das disciplinas de Gestão de Portfólio e Projeto / Métodos de Desenvolvimento de _Software_ da Faculdade UnB Gama. A estimativa de três pontos utilizará as estimativas levantadas nas duas outras técnicas para definir valores de custo prováveis, otimistas e pessimistas para cada atividade. O valor do custo estimado será dado pela seguinte fórmula:

<p align = "center" >![equacao-estimativa-tres-pontos](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/imagens/equacao-estimativa-tres-pontos.png)

Na fórmula, P é a previsão pessimista, M é a previsão média e O é a previsão otimista.

As estimativas de custo serão apresentadas em um documento que define as estimativas de custos da atividades.

### 2.2. Determinar Orçamento

O orçamento do projeto será determinado tendo como base a estrutura analítica do projeto (EAP), as estimativas de custo e os recursos necessários ao projeto. Para determinar o orçamento, será utilizada a opnião especializada, sob a ótica da experiência geral da equipe em relação ao desenvolvimento, bem como os recursos mínimos para garantir um fluxo de trabalho constante. Tal atividade terá como saída um documento contendo a linha de base de desempenho dos custos.

### 2.3. Controlar Custos

O controle de custos terá como base o plano de gerenciamento de custos e informações coletadas acerca do desempenho do trabalho dos envolvidos no projeto. Esse controle será feito por meio do gerenciamento do valor agregado.

As principais dimensões analisadas serão o valor planejado (VP), estimado, em horas, pela gerência do projeto, o valor agregado (VA), que representa o valor do trabalho terminado - calculado por meio da multiplicação das horas planejadas pela porcentagem concluída de cada atividade - e o custo real (CR), que expressa o quanto foi efetivamente gasto na execução do trabalho - calculado pela multiplicação das horas gastas pelos integrantes do projeto pelo preço da hora de cada um. Com tais valores obtidos, serão calculados e gerenciados a variação de custos - VC, definida pela diferença entre o valor agregado e o custo real. Essa taxa de variação será convertida em índice de desempenho de custos. Ambos serão detalhados posteriormente.

## 3. Unidades de Medida e Precisão

As unidades de medida dos recursos a serem utilizadas e suas respectivas precisões esperadas estão descritas na tabela abaixo:

| Recurso | Unidade de Medida | Cálculo | Precisão |
|:---:|:---:|:---:|:---:|
| Integrante da Equipe de Desenvolvimento | Reais (R$) | (Tempo de Trabalho) x (Preço do Tempo de Trabalho) | Preço do tempo de trabalho em reais e tempo de trabalho em horas |
| Integrante da Equipe de Gerência | Reais (R$) | (Tempo de Trabalho) x (Preço do Tempo de Trabalho) | Tempo de trabalho em horas e preço do tempo de trabalho em reais |
| _Coaches_ | Reais (R$) | (Tempo de Trabalho) x (Preço do Tempo de Trabalho) | Tempo de trabalho em horas e preço do tempo de trabalho em reais |

## 4. Procedimentos Organizacionais Associados

As estimativas de custo, definições de orçamento e controle de custo terão como base a EAP, a linha de base do escopo e o cronograma. Tais artefatos previamente produzidos servirão para estimar e comparar estimativas com resultados atuais, gerando consistência nessas atividades.

## 5. Regras de Medição de Desempenho

A medição de desempenho dos custos será dada pelo Gerenciamento do Valor Agregado (GVA). Esse gerenciamento será baseado na Variação do Custo e no Índice de Desempenho de Custo.

A Variação do Custo (_Cost Variance_ ou CV) é calculada pela diferença entre o Valor Agregado (_Earned Value_ ou EV) e o Custo Real (_Actual Cost_ ou AC).
<p align = "center" >CV = EV - AC

O Índice de Desempenho de Custo (_Cost Performance Index_ ou CPI) é calculado pela razão entre o Valor Agregado (_Earned Value_ ou EV) e o Custo Real (_Actual Cost_ ou AC).
<p align = "center" >CPI = EV / AC

## 6. Referências Bibliográficas

* PMI (PROJECT MANAGEMENT INSTITUTE). Um Guia do Conhecimento em Gerenciamento de Projetos (Guia PMBOK®) – Quinta Edição. Newtown Square: Project Management Institute, 2009.