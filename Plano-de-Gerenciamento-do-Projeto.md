***
### Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 15/09/2016 | 1.0 | Estrutura de tópicos | João Vitor Araujo |
| 16/09/2016 | 2.0 | Linha de base do tempo | Sabryna Sousa |
| 18/09/2016 | 3.0 | Plano de gerenciamento de configuração, linha de base do escopo e comunicação entre as partes interessadas | Renata Soares |
| 19/09/2016 | 4.0 | Ciclo de vida do projeto e adequação ao PMBOK | Mateus Manuel |
| 20/09/2016 | 5.0 | Linha de base do custo | João Vitor Araujo |
| 20/09/2016 | 6.0 | Manutenção da integridade das linhas de base  | Mateus Manuel |
| 20/09/2016 | 7.0 | Introdução e gerenciamento de mudança | João Vitor Araujo |
| 21/09/2016 | 8.0 | Adequação do Modelo Proposto pelo PMBOK | Sabryna Sousa |
-----

[1. Introdução](#1-introdução)  
[2. Ciclo de Vida do Projeto](#2-ciclo-de-vida-do-projeto)  
[3. Adequação do Modelo Proposto pelo PMBOK](#3-adequação-do-modelo-proposto-pelo-pmbok)  
[4. Plano de Gerenciamento de Mudanças](#4-plano-de-gerenciamento-de-mudanças)  
[5. Plano de Gerenciamento de Configuração](#5-plano-de-gerenciamento-de-configuração)   
[6. Manutenção da Integridade das Linhas de Base](#6-manutenção-da-integridade-das-linhas-de-base)   
[7. Comunicação entre as Partes Interessadas](#7-comunicação-entre-as-partes-interessadas)   
[8. Linha de Base do Escopo](#8-linha-de-base-do-escopo)   
[9. Linha de Base do Cronograma](#9-linha-de-base-do-cronograma)   
[10. Linha de Base de Custo](#10-linha-de-base-de-custo)   
[11. Planos de Gerenciamento](#11-planos-de-gerenciamento)   
[12. Referências Bibliográficas](#22-referências-bibliográficas)   

------------------------------------

## 1. Introdução

Este documento tem como objetivo apresentar o Plano de Gerenciamento do Projeto do aplicativo Missão Nascente, definindo o ciclo de vida a ser utilizado no projeto e como ele será aplicado. Ele também define as linhas de base e como ocorrerá a integração do projeto. Por fim, apresenta os _links_ para os planos de gerenciamento do projeto.

## 2. Ciclo de Vida do Projeto

Partindo da premissa de que o projeto se situa dentro de duas disciplinas do curso de Engenharia de _Software_, o mesmo tem um ciclo de vida um pouco peculiar. Isso porque tenta combinar as fases do processo unificado de desenvolvimento de _software_ com as fases de um projeto.

Para tal alinhamento entre ciclos, é necessário entender que o RUP não será completamente executado, como a própria Estrutura Analítica do Projeto demonstra. Assim, serão realizadas iterações de iniciação, de elaboração e de construção. Cada um com um objetivo em particular.

A primeira fase tem o intuito de estabelecer uma visão comum sobre o produto que será desenvolvido. A de elaboração tem a finalidade de delimitar a arquitetura sobre a qual o _software_ será desenvolvido e, desta forma, implementar casos para verificar justamente a arquitetura. Por fim, a de construção para tornar a implementação mais maciça e aplicar um volume de testes. Devido a mudança para a outra metodologia de desenvolvimento, a fase de construção não será totalmente executada e a de transição nem será iniciada.

De maneira semelhante o projeto passará por uma mutação na forma de ser gerenciado. Na primeira etapa, será seguido o seguinte fluxo: _iniciação - planejamento - execução - monitoramento e controle - encerramento_. Tal visão é igual ao que o PMBOK detalha. Tanto que a primeira fase é marcada pelo o Termo de Abertura do Projeto, que proporciona um olhar de como o projeto será gerenciado. Na segunda fase, todo o projeto será planejado, definindo os processos de gerenciamento para as áreas do projeto, como riscos, escopo, tempo, custo, qualidade, recursos humanos, aquisições e partes interessadas. No monitoramento e controle e na execução será posto em prática o planejamento definido, já no encerramento serão relatadas as experiências vivenciadas no projeto.

## 3. Adequação do Modelo Proposto pelo PMBOK

Grande parte do modelo sugerido pelo PMBOK será seguido, com exceção de algumas nuances. Como na fase de iniciação, que já se espera que era seja um pouco mais longa do que o normal, pois no início da disciplina é desperdiçado um certo tempo para montagem dos grupos de trabalhos e dos temas a serem explorados.

Outro fator é o tempo para o planejamento e execução do projeto. Por ser um pouco restrito, ambas atividades serão executados em alguns momentos em paralelo, de modo que, o planejamento será afetado diretamente pelo decorrer do desenvolvimento do produto. Tal fato influenciará no monitoramento e controle. De qualquer maneira, a proposta do PMBOK se encaixa no projeto do aplicativo Missão Nascente.

Na tabela abaixo é possível observar como o PMBOK foi utilizado na área de Integração do projeto:

![Integração](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-MissaoNascente/imagens/integracao.png)

Para as demais áreas, o detalhamento das atividades pode ser visto na [Adequação do Modelo Proposto pelo PMBOK](https://github.com/fga-gpp-mds/2016.2-MissaoNascente/wiki/Adequa%C3%A7%C3%A3o-do-Modelo-Proposto-pelo-PMBOK).

## 4. Plano de Gerenciamento de Mudanças

 O desenvolvimento se dará em duas etapas: uma baseada no RUP e outra baseada no Scrum. O modo como as mudanças serão assimiladas são distintos em relação a cada um dos ciclos de vida. Segundo o [PMBOK](#22-referências-bibliográficas), existem, pelo menos, três tipos de mudanças:

* Ação corretiva: Ação com o intuito de corrigir erros da equipe, visando realinhar o projeto;
* Ação preventiva: Ação tomada para reduzir a probabilidade de que um risco ocorra;
* Reparo de defeito: Busca consertar algum defeito no projeto ou no produto final.

Na primeira etapa, as mudanças serão avaliadas pela equipe de gerência - que assumirão o papel de gerentes de mudança. Caberá a eles definirem se uma| 20/09/2016 | 6.0 | Manutenção da integridade das linhas de base  | Mateus Manuel mudança será ou não assimilada ao projeto, avaliando quais artefatos e etapas serão afetados, reajustando o cronograma de acordo com isso. Na segunda etapa, as mudanças serão assimiladas no início de cada _sprint_, na reunião de planejamento dela, em uma decisão tomada pela equipe ágil de desenvolvimento. 

## 5. Plano de Gerenciamento de Configuração

O projeto possuirá dois tipos de produtos resultantes das atividades planejadas ([que estão listadas no cronograma](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/imagens/Cronograma-JBB.png)), que são documentos e o código do _software_. Nos documentos, haverá uma tabela contendo o histórico de revisões com as seguintes informações: a data, a versão, a descrição e o autor da revisão. A tabela deve ficar localizada no início do documento. O formato para esses campos são:   
* **Data**: dia/mês/ano, o dia e o mês possuirão dois dígitos e o ano possuirá quatro dígitos.  
* **Versão**: n.0, onde n é o número da versão que se inicia em 1. As versões devem ser colocadas em forma crescente. Exemplo de versões: 1.0, 2.0, 3.0.   
* **Descrição**: texto indicando o que foi revisado no documento iniciado com letra maiúscula.   
* **Autor**: nome do integrante do grupo que produziu aquela versão.  

No código, será realizado um controle de versão de forma que todos os integrantes possam ter o histórico, a data, a descrição, os responsáveis e o escopo de cada versão e uma integração contínua. Todas as práticas, ferramentas e políticas que serão adotadas na configuração do _software_ está disponível no [Plano de Gerenciamento de Configuração de _Software_](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o-de-Software).

## 6. Manutenção da Integridade das Linhas de Base

A fim de manter sólida as linhas de base do projeto é estipulado medidas que vão garantir que nenhuma seja mal administrada na execução do projeto. Desta forma, o escopo sempre será validado com o cliente, de maneira que qualquer mudança necessitará de sua aprovação. O tempo será mantido a partir de medições com as planilhas de horas que cada integrante do grupo registra a hora de início e término da atividade que está realizando. Por fim, o custo será gerenciado com medições em planilhas que registrarão o custo de cada atividade e o cálculo do valor agregado e das aquisições realizadas.

## 7. Comunicação entre as Partes Interessadas

A comunicação entre as partes interessadas está descrita no [Plano de Gerenciamento das Partes Interessadas](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Plano-de-Gerenciamento-das-Partes-Interessadas).

## 8. Linha de Base do Escopo

A declaração de escopo do projeto e os processos que o envolvem encontram-se no [Plano de Gerenciamento de Escopo](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Plano-de-Gerenciamento-de-Escopo) e a listagem das tarefas do projeto organizadas de forma hierárquica encontra-se na [Estrutura Analítica do Projeto](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Estrutura-Anal%C3%ADtica-do-Projeto).

## 9. Linha de Base do Cronograma

A linha de base do cronograma corresponde ao cronograma aprovado pelos envolvidos, com datas de início e fim, para que tenha-se um controle do que foi planejado e das mudanças que podem ocorrer ao decorrer do projeto. 
* [Cronograma](https://github.com/fga-gpp-mds/2016.2-MissaoNascente/wiki/Cronograma)

## 10. Linha de Base de Custo

A linha de base de custo é o orçamento planejado e aprovado pela equipe de gerência do projeto. A linha de base de custo está resumida no [Termo de Abertura do Projeto](https://github.com/fga-gpp-mds/2016.2-MissaoNascente/wiki/Termo-de-Abertura-do-Projeto), no qual o orçamento é definido através de uma estimativa baseada em horas de trabalho por semana, além de aquisições de equipamentos. Para uma descrição mais detalhada da previsão de custo, há uma [Planilha de Custo Estimado](), definindo o tempo e o custo estimado de cada atividade da primeira fase do projeto. Tal levantamento foi feito por meio de opinião especializada, estimativa análoga e estimativas de três pontos (Análise PERT).

## 11. Planos de Gerenciamento

Planos que foram feitos para a execução, monitoramento e controle da Missão Nascente:

* [Plano de Gerenciamento de Escopo](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Plano-de-Gerenciamento-de-Escopo)

* [Plano de Gerenciamento dos Requisitos](https://github.com/fga-gpp-mds/2016.2-MissaoNascente/wiki/Plano-de-Gerenciamento-dos-Requisitos)

* [Plano de Gerenciamento do Cronograma](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Plano-de-Gerenciamento-do-Cronograma)

* [Plano de Gerenciamento de Custo](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Plano-de-Gerenciamento-de-Custo)

* [Plano de Gerenciamento de Comunicação](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Plano-de-Gerenciamento-de-Comunica%C3%A7%C3%A3o)

* [Plano de Gerenciamento de Riscos](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Plano-de-Gerenciamento-de-Riscos)

* [Plano de Gerenciamento das Partes Interessadas](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Plano-de-Gerenciamento-das-Partes-Interessadas)

* [Plano de Gerenciamento da Integração do Projeto](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Plano-de-Gerenciamento-da-Integra%C3%A7%C3%A3o-do-Projeto)

* [Plano de Gerenciamento de Qualidade](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Plano-de-Gerenciamento-de-Qualidade)

* [Plano de Gerenciamento de Configuração de _Software_](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o-de-Software)

* [Plano de Gerenciamento de Recursos Humanos](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Plano-de-Gerenciamento-de-Recursos-Humanos)

* [Plano de Gerenciamento de Aquisições](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Plano-de-Gerenciamento-de-Aquisi%C3%A7%C3%B5es)

## 12. Referências Bibliográficas

* PMI (PROJECT MANAGEMENT INSTITUTE). Um Guia do Conhecimento em Gerenciamento de Projetos (Guia PMBOK®) – Quinta Edição. Newtown Square: Project Management Institute, 2009.