### Histórico de Revisões

| Data      | Versão | Descrição     | Autor   |
|:---------:|:------:|:-------------:|:-------:|
| 17/09/2016 | 1.0 | Adicionando Tópicos | Mateus Manuel |   
| 18/09/2016 | 2.0 | Introdução, processo de coleta e de documentação dos requisitos, gerenciamento de priorização e configuração dos requisitos e matriz de rastreabilidade | Mateus Manuel |
| 18/09/2016 | 3.0 | Revisão e descrição dos elementos da matriz | Renata Soares |

-----

[1. Introdução](#1-introdução)   
[2. Processo de coleta e de documentação dos requisitos](#2-processo-de-coleta-e-de-documentação-dos-requisitos)   
[3. Gerenciamento de priorização e configuração dos requisitos](#3-gerenciamento-de-priorização-e-configuração-dos-requisitos)   
[4. Matriz de rastreabilidade](#4-matriz-de-rastreabilidade)   
[5. Descrição dos Elementos da Matriz](#5-descrição-dos-elementos-da-matriz)      
[6. Referências bibliográficas](#6-referências-bibliográficas)   

-----

### 1. Introdução

Os requisitos são uma parte fundamental do projeto, pois relatam as condições e a capacidade que o produto, no caso o _software_, vai estar de acordo. Deste modo, o seguinte plano tem como objetivo descrever como os requisitos serão analisados, documentados e gerenciados.

### 2. Processo de coleta e de documentação dos requisitos

Para que se consiga levantar os requisitos de forma eficaz será utilizado principalmente duas técnicas de interação com as partes envolvidas: a entrevista e o _brainstorming_.

* **Entrevista**: A utilização dessa técnica se deve ao fato de que o cliente idealizador do projeto, o Jardim Botânico de Brasília, está localizado geograficamente distante da equipe de gerência e de desenvolvimento. Por isso, viu-se a necessidade da adoção de uma técnica que seja concisa com o propósito de delimitar, mas ao mesmo tempo enriquecer as informações. Um ponto importante a ser adotado é o mecanismo para controle da entrevista, para que não se perca o foco do que está sendo discutido ao passar do tempo. No caso, um roteiro com tópicos,
onde esses tópicos conduzirão o andamento da entrevista.

* **_Brainstorming_**: O principal benefício dessa técnica advém de um dos seus princípios, que é a produção de uma alta quantidade de ideias. Ela será primordial para a parte inicial da projeto em que ambos ainda não tem uma visão sobre o produto. Será mais adotado na interação entre as equipes de gerência e de desenvolvimento.  

Dessa maneira, fazendo uso de tais técnicas será conduzido o processo de levantamento de requisitos da seguinte maneira.

![Processo dos requisitos](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/imagens/processo-matriz.jpg)

Descrição das atividades do processo:

* **Analisar Problema**: Nesta atividade procura-se reconhecer qual é o principal aflito que será solucionado com o desenvolvimento do aplicativo.

* **Identicar Necessidades**: A partir do problema identificado, levanta-se o que gera a carência de uma solução. Ou seja, verificar o que o cliente precisa, mas em uma visão holística.

* **Coletar Características**: Visa-se nessa atividade coletar peculiaridades do domínio que está sendo explorado. Expandindo assim a visão sobre as necessidades.

* **Definir Requisitos**: Com base nas atividades anteriores, devem ser esclarecidas as funcionalidades do sistema. Há uma relação direta entre as funcionalidades do sistema e os requisitos, sendo necessário questionar "o que o sistema deve fazer?" para identificar os requisitos.

* **Identificar Casos de Uso**: Essa atividade proporciona uma visão mais elaborada da interação dos atores com o sistema que está se analisando.

### 3. Gerenciamento de priorização e configuração dos requisitos

A priorização dos requisitos teve como suporte a experiência da equipe em identificar quais requisitos são mais facilmente implementados, bem como a premência da equipe do JBB em determinar o conteúdo que estará presente no aplicativo.

A configuração dos requisitos está estritamente ligada ao processo anteriormente citado, pois o mesmo espelha bem a matriz de rastreabilidade concebida. Isso porque partindo de um nível de abstração mais elevado para um mais aceitável, definiu-se que a rastreabilidade será regida da seguinte maneira: _problema - necessidades - características - requisitos - casos de uso_. A inspiração para tal vem da forma de que o RUP organiza o quesito de gerenciamento de requisitos.

Os índices de cada parte da matriz identifica e mantém a navegabilidade e a dependência entre os níveis superiores e inferiores de abstração. O índice iniciados com a letra 'P' são problemas, com a letra 'N' são necessidades, com a letra 'C' são características, com a letra 'R' são requisitos e com as letras 'UC' são casos de uso. Os números dos índices são incrementais, por exemplo, o caso de uso UC1.1.1.1 possui uma ligação com o requisito R1.1.1.1 que possui uma ligação com a característica C1.1.1 que possui uma ligação com a necessidade N1.1 que possui uma ligação com problema P1. Após a letra, devem ser escritos números separados por pontos que ordenam elementos da mesma categoria. O uso do índice possibilita a rastreabilidade, pois pode-se aferir que o caso de uso UC1.1.1.1 tem dependência com o problema P1.

### 4. Matriz de rastreabilidade

![Matriz de Rastreabilidade](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/imagens/rastreabilidade2.png)

[Clique aqui para visualizar em modo de paisagem](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/imagens/rastreabilidade.png)

Na matriz, está representado a prioridade definida entre os casos de uso, sendo o [UC01] o primeiro a ser executado e o [UC12] o último.

### 5. Descrição dos elementos da matriz

Nas tabelas abaixo, estão descritas as informações (ID e descrição) de todos os problemas, necessidades, características, requisitos e casos de uso que estão na matriz de rastreabilidade de requisitos:

| ID      | Problema | Descrição                                                                                                                                                                                                                                                                                                                                                     |
|---------|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **P1** | Ausência de Ludicidade na trilha | Esse problema representa a ausência de técnicas lúdicas como jogos na educação ambiental realizada na visita orientada à trilha do Jardim Botânico de Brasília. Atualmente, a visita é guiada por biólogos que relatam a ineficiência do compartilhamento de informações de forma verbal devido ao numeroso grupo de visitantes e a acústica ruim do local.   |

| ID       | Necessidade                         | Descrição                                                                                                                                                      |
|----------|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **N1.1** | Educação Ambiental                  | O Jardim Botânico de Brasília realiza visitas orientadas com a pretensão de  educar biologicamente os visitantes.                                              |
| **N1.2** | Incentivo ao retorno dos visitantes | Atualmente, o retorno dos visitantes à trilha é escasso, fazendo com que ele perca informações aderentes á outros períodos sazionais diferentes de sua visita. |   

| ID         | Característica             | Descrição                                                                                                                                                                             |
|------------|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **C1.1.1** | Exploração das informações | A exploração das informações disponibilizará um detalhamento de todas as informações acerca dos elementos da trilha de forma que o visitante não obtenha um conhecimento superficial. |
| **C1.1.2** | Instrução para o visitante | Orientação para o visitante promovendo um apoio constante de forma que o mesmo não fique perdido.                                                                                     |
| **C1.1.3** | Interação com o ambiente   | Interação física com o ambiente para aprimorar a exploração dos elementos da trilha.                                                                                                  |
| **C1.2.1** | Identificar visitante      | Atribuir dados ao visitante possibilitando um controle de suas ações. Em seu retorno, seus dados serão incrementados.                                                                 |
| **C1.2.2** | Divisão sazonal            | Divisão de um ano em períodos com diferentes informações relevantes dos elementos da trilha.                      

| ID           | Requisito                         | Descrição                                                                                                                                                                                        |
|--------------|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **R1.1.1.1** | Detalhar informações              | O sistema deve detalhar as informações dos elementos da trilha para aprimorar o conhecimento do visitante.                                                                                       |
| **R1.1.2.1** | Orientar visita a trilha          | O sistema deve guiar o visitante na trilha, mostrando a ordem dos elementos a serem explorados para orientar o visitante em sua trajetória.                                                      |
| **R1.1.2.2** | Guiar navegabilidade              | O sistema deve guiar o usuário em seu primeiro acesso no aplicativo, explicando como deve ser usado para que não seja gasto tempo com o aprendizado acerca da navegabilidade do Missão Nascente. |
| **R1.1.3.1** | Limitar acesso à camêra           | O sistema deve limitar o acesso à camêra para que o visitante não fique focado somente no aparelho eletrônico durante a visita à trilha.                                                         |
| **R1.1.3.2** | Catalogar elementos               | O sistema deve catalogar os elementos para que o usuário possa acessar suas informações sempre que desejar.                                                                                      |
| **R1.2.1.1** | Autenticar visitante              | O sistema deve autenticar o visitante e reconhecer os dados inerentes à ele se houver para o uso do aplicativo.                                                                                  |
| **R1.2.1.2** | Atribuir recompensas ao visitante | O sistema deve recompensar o visitante para incentivar o uso do aplicativo.                                                                                                                      |
| **R1.2.2.1** | Categorizar elementos             | O sistema deve categorizar os elementos de acordo com o seu período sazonal para diferenciar as diferentes informações dos diferentes períodos.                                                  |
| **R1.2.2.2** | Alerta de novo período            | O sistema deve alertar sempre que um período sazonal mudar para que o visitante retorne à trilha.                                                                                                |                                                                    |

| ID        | Caso de Uso            | Descrição                                                                                                                                         |
|-----------|------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| **UC01** | Manter Usuário         | [Especificação de Manter Usuário](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/UC-01---Manter-Usu%C3%A1rio)                  |
| **UC02** | Realizar _Login_       | [Especificação de Realizar _Login_](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/UC-02---Realizar-Login)                     |
| **UC03** | Acessar Almanaque      | [Especificação de Acessar Almanaque](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/UC-03---Acessar-Almanaque)                 |
| **UC04** | Acessar Elemento       | [Especificação de Acessar Elemento](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/UC-04---Acessar-Elemento)                   |
| **UC05** | Registrar Elemento     | O usuário registra um elemento da trilha no aplicativo.                                                                                           |
| **UC06** | Realizar Aventura      | O usuário é orientado pela trilha por professores virtuais.                                                                                       |
| **UC07** | Acessar _Ranking_      | O usuário acessa o _ranking_ que ordena todos os usuários do aplicativo de acordo com a sua pontuação adquirida através do registro de elementos. |
| **UC08** | Acessar Conquistas     | O usuário acessa as suas conquistas adquiridas através do uso do aplicativo.                                                                      |
| **UC09** | Realizar Tutorial      | O usuário é orientado acerca da utilização do aplicativo.                                                                                         |
| **UC10** | Responder Questões     | O usuário responde questões para obter mais energia possibilitando-o de registrar elementos.                                                      |
| **UC11** | Fotografar Elemento    | O usuário fotografa o elemento após o registro.                                                                                                   |
| **UC12** | Visualizar Notificação | O usuário visualiza a notificação de algum evento relevante.                                                                                      |

### 6. Referências bibliográficas

* RUP. Conceitos: Rastreabilidade. Disponível em: http://www.funpar.ufpr.br:8080/rup/process/workflow/requirem/co_trace.htm. Acesso em 18 de setembro de 2016.

* PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: _Project Management Institute_, 2013.
