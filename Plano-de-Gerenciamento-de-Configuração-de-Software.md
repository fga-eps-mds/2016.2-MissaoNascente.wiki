### Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|25/08/2016| 0.1 | Adicionando os tópicos do documento | Renata Soares|
|25/08/2016| 0.2 | Introdução | Renata Soares|
|26/08/2016| 0.3 | Gerenciamento da Configuração de _Software_| Renata Soares|

[1. Introdução](#1-introdução)  
[2. Gerenciamento da Configuração de _Software_](#2-gerenciamento-da-configuração-de-software)   
[3. Ferramentas](#3-ferramentas)   
[4. _Deployment_](#4-deployment)

### 1. Introdução
#### 1.1 Propósito

Este plano de gerência especificará todas as práticas e ferramentas que serão utilizadas na configuração do (NOME_DO_APP) visando a rastreabilidade da evolução do sistema, pois o desenvolvimento ocorrerá em múltiplas diretrizes, e a disponibilização do _software_ para se tornar acessível ao público.

#### 1.2 Escopo

A proposta do plano de gerência de configuração de _software_ consiste em realizar uma integração contínua e o _deployment_ do projeto. 

#### 1.3 Visão geral

Primeiramente, serão apresentas as atividades planejadas para o gerenciamento, depois serão apresentadas as ferramentas utilizadas e as principais práticas relacionadas e uma descrição do planejamento do _deployment_ do projeto.

### 2. Gerenciamento da Configuração de _Software_

O gerenciamento da configuração de _software_ adotará algumas práticas que serão apresentadas neste tópico baseadas na característica do projeto de obter vários desenvolvedores com múltiplas linhas de desenvolvimento e uma integração constante de entregas para evolução do sistema.  
Será realizada uma integração contínua utilizando a ferramenta _Jenkins_ que irá garantir que toda vez que uma nova entrega for incluída ao sistema passe por todos os testes de forma a evitar erros no projeto.      
Outra prática que será incorporada ao projeto é o controle de versão de forma que todos os integrantes possam ter o histórico, a data, a descrição, os responsáveis e o escopo de cada versão. Essa prática facilita a manutenção do _software_, o gerenciamento da equipe, a mesclagem das múltiplas diretrizes do projeto e a autonomia dos desenvolvedores, pois qualquer mudança que seja realizada no repositório local do desenvolvedor não interferirá sobre os demais repositórios (remotos e locais). 

### 3. Ferramentas   
#### 3.1 _Jenkins_   
#### 3.2 _GitHub_  

### 4. _Deployment_   