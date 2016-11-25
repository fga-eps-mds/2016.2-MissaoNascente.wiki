### Histórico de Revisões
|    Data    |  Versão  |          Descrição          |     Autor     |
|:----------:|:--------:|:---------------------------:|:-------------:|
| 20/08/2016 |   1.0    |      Início do documento    |  Roger Lenke  |
| 21/08/2016 |   2.0    |        Introdução           |  Roger Lenke  |
| 21/08/2016 |   3.0    |       Posicionamento        |  Ronyell Henrique|
| 21/08/2016 |   4.0    |       Descrição dos Envolvidos e dos Usuários        |  Allan Jefrey|
| 21/08/2016 |   5.0    |    Visão Geral do Produto   | Igor Gabriel|
| 21/08/2016 |   6.0    |     Recursos do Programa    | Hugo Alves|
| 21/08/2016 |   7.0    |        Restrições           | Hugo Alves|   
| 21/08/2016 |   8.0    |     Intervalos de Qualidade | João Paulo Nunes |
| 30/08/2016 |   9.0    |     Alterações nos Tópicos 6 e 7 | Allan Jefrey, Hugo Alves, Igor Gabriel, João Paulo, Roger Lenke, Ronyell Henrique |
|24/11/2016| 10.0 | Comentário de GPP | Renata Soares |
-----
[1. Introdução](#1-introdução)  
[2. Posicionamento](#2-posicionamento)  
[3. Descrição dos Envolvidos e dos Usuários](#3-descrição-dos-envolvidos-e-dos-usuários)  
[4. Visão Geral do Produto](#4-visão-geral-do-produto)  
[5. Recursos do Produto](#5-recursos-do-produto)  
[6. Restrições](#6-restrições)  
[7. Faixas de Qualidade](#7-faixas-de-qualidade)  

------------------------------------

### 1. Introdução
#### 1.1 Finalidade

<p align="justify">Este documento tem a finalidade de estabelecer uma visão geral sobre o aplicativo Missão Nascente, esclarecendo suas características e necessidades.

#### 1.2 Escopo

<p align="justify">O Jardim Botânico de Brasília, ou JBB, é a instituição que controla o espaço de mesmo nome, cujo as atividades são: desenvolver projetos de pesquisa, atividades de educação ambiental orientadas para a conservação da biodiversidade e preservar as coleções de plantas do cerrado. O Missão Nascente possibilita uma maior integração dos visitantes com o espaço do JBB, em especial a Trilha da Nascente do Córrego Cabeça de Veado, estimulando o maior interesse no aprendizado e o retorno periódico. Também é instigada uma competição entre os usuários com um sistema de *rankings* e coleções, onde o principal elemento colecionável é o conhecimento.

#### 1.3 Referências Bibliográficas

JARDIM BOTÂNICO DE BRASÍLIA. Quem somos. Disponível em: <http://www.jardimbotanico.df.gov.br/institucional/quem-somos/>. Acesso em 20 agosto de 2016 às 21:30.

#### 1.4 Visão geral

<p align="justify">Este documento contém detalhes das características a respeito do _software_ a ser construído, tornando evidentes os problemas que estimularam sua criação e as soluções a eles propostas. A organização aqui utilizada se dá da seguinte maneira: inicialmente estarão apresentadas as razões que influenciaram o desenvolvimento da aplicação, assim como a descrição dos envolvidos. No fim, são mostrados os recursos do produto, suas funcionalidades e os aspectos para medição de qualidade.

<br>
### 2. Posicionamento

#### 2.1  Oportunidade de Negócios
<p align="justify">É cada vez mais evidente que a população - principalmente os jovens estudantes - vivencia uma fase tecnologicamente intensa, 
em que locais como o Jardim Botânico de Brasília, que é um espaço interessante para o aprendizado e para o envolvimento com a 
biodiversidade, acabam perdendo o verdadeiro foco que deveriam ter, considerando a importância ecológica e didática que possuem. 
Dessa forma, o Missão Nascente visa auxiliar e motivar as pessoas durante visitas ao local, para maior absorção do conhecimento e interação 
com a natureza.

#### 2.2  Descrição do Problema
<table style="width:100%">
  <tr>
    <td><b>O problema seria</b></td>
    <td>a falta de incentivo para retornar ao JBB e o desinteresse em relação às informações ecológicas apresentadas</td> 
  </tr>
  <tr>
    <td><b>que afeta</b></td>
    <td>os visitantes do Jardim Botânico</td> 
  </tr>
  <tr>
    <td><b>cujo impacto é</b></td>
    <td>o desinteresse em explorar o espaço e gerar um conhecimento superficial sobre o cerrado</td> 
  </tr>
   <tr>
    <td><b>e uma boa solução seria</b></td>
    <td>uma aplicação que estimulasse os visitantes a explorar a área com mais interesse, aprendendo mais sobre a vegetação local e despertando o sentimento de retorno para obter mais informações.</td> 
  </tr>
</table>

#### 2.3  Sentença de Posição do Produto
<table style="width:100%">
  <tr>
    <td><b>Para</b></td>
    <td>visitantes do JBB</td> 
  </tr>
  <tr>
    <td><b>que</b></td>
    <td>precisam de um estímulo para explorar a Trilha da Nascente do Córrego Cabeça de Veado</td> 
  </tr>
  <tr>
    <td><b>o</b></td>
    <td>Missão Nascente é um aplicativo <i>mobile</i></td> 
  </tr>
   <tr>
    <td><b>que</b></td>
    <td>traz o aprendizado de forma autônoma aos visitantes</td> 
  </tr>
   <tr>
    <td><b>diferente de</b></td>
    <td>visitas guiadas por funcionários e do aplicativo Jardim Botânico da Madeira</td> 
  </tr>
   <tr>
    <td><b>nosso produto</b></td>
    <td>oferece uma forma interativa e gamificada de conhecer mais sobre o cerrado..</td> 
  </tr>
</table>

<br>
### 3. Descrição dos Envolvidos e dos Usuários

#### 3.1  Resumo dos Envolvidos
<table style="width:100%">
  <tr>
    <td><b>Nome</b></td>
    <td><b>Descrição</b></td>
    <td><b>Responsabilidade</b></td>
  </tr>
  <tr>
    <td>Equipe de Desenvolvimento</td>
    <td>Estudantes da Universidade de Brasília da disciplina de Métodos de Desenvolvimento de <i>software</i>.</td>
    <td>Desenvolver e implementar o <i>software</i> descrito neste documento.</td>
  </tr>
  <tr>
    <td>Equipe de Gestão do Projeto</td>
    <td>Estudantes da Universidade de Brasília da disciplina de Gestão de Portfólios e Projetos <i>de software</i>.</td>
    <td>Desenvolvimento da aplicação, identificando possíveis problemas e apontando caminhos e soluções.</td>
  </tr>
  <tr>
    <td>Clientes</td>
    <td>Colaboradores da Superintendência técnico científica do Jardim Botânico (SUTEC).</td>
    <td>Disponibilizar informações, que deverão estar contidas na aplicação para a transferência aos usuários.</td>
  </tr>
</table>

#### 3.2  Resumo dos Usuários
<table style="width:100%">
  <tr>
    <td><b>Nome</b></td>
    <td><b>Descrição</b></td>
  </tr>
  <tr>
    <td>Visitante</td>
    <td>Pessoa que irá visitar o JBB e deseja se relacionar de uma forma mais descontraída com o cerrado e seus elementos</td>
  </tr>
</table>

#### 3.3  Ambiente do Usuário
<p align="justify">O <i>software</i> será utilizado através de dispositivos móveis que possuam o sistema operacional <i>Android</i>. O aparelho deverá ter a versão do <i>Android</i> igual ou superior a 4.4 KitKat.

#### 3.4  Perfis dos Envolvidos
##### 3.4.1 Equipe de Gestão de Projeto
<table style="width:100%">
  <tr>
    <td><b>Representantes</b></td>
    <td>João Vitor Araujo Moura<br>Mateus Manuel Rodrigues Bezerra<br>Renata Soares dos Santos<br>Sabryna de Sousa Pessoa</td>
  </tr>
  <tr>
    <td><b>Descrição</b></td>
    <td>Gerentes de Projeto.</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Estudantes da Universidade de Brasília da disciplina de Gestão de Portifólio e Projetos de <i>Software</i>.</td>
  </tr>
  <tr>
    <td><b>Responsabilidades</b></td>
    <td>Estabelecer metas e prazos, assim como organizar a equipe conduzindo-a aos objetivos propostos.</td>
  </tr>
  <tr>
    <td><b>Critérios de Sucesso</b></td>
    <td>Manter a equipe comprometida com o projeto, contribuir com o crescimento profissional da equipe de desenvolvimento, estabelecer um processo de desenvolvimento de <i>software</i> bem definido e entregar o produto dentro do prazo, custo e nível de qualidade planejados.</td>
  </tr>
  <tr>
    <td><b>Envolvimento</b></td>
    <td>Alto.</td>
  </tr>
  <tr>
    <td><b>Comentários/Problemas</b></td>
    <td> O desafio em gerenciar um projeto com clientes reais para que obtenha sucesso na aplicação. </td>
  </tr>
</table>

##### 3.4.2 Equipe de Desenvolvimento
<table style="width:100%">
  <tr>
    <td><b>Representantes</b></td>
    <td>Allan Jefrey Pereira Nobre<br>Hugo Alves dos Santos Barbosa<br>Igor Gabriel Marciano Evangelista<br>João Paulo Nunes Soares<br>Roger da Silva Lenke<br>Ronyell Henrique dos Santos</td>
  </tr>
  <tr>
    <td><b>Descrição</b></td>
    <td>Desenvolvedores.</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Estudantes da Universidade de Brasília da disciplina de Métodos de Desenvolvimento de <i>Software</i> (MDS).</td>
  </tr>
  <tr>
    <td><b>Responsabilidades</b></td>
    <td>Desenvolvimento, implementação e testagem da aplicação.</td>
  </tr>
  <tr>
    <td><b>Critérios de Sucesso</b></td>
    <td>Entrega do <i>software</i> com as funções requisitadas implementadas dentro do prazo estipulado.</td>
  </tr>
  <tr>
    <td><b>Envolvimento</b></td>
    <td>Alto.</td>
  </tr>
  <tr>
    <td><b>Comentários/Problemas</b></td>
    <td>O desafio em lidar com as peculiaridades de uma aplicação <i>Android</i> em um projeto de porte maior do que qualquer outro feito pelos integrantes da equipe de desenvolvimento, além do fator programar em equipe, que é uma grande novidade para os desenvolvedores.</td>
  </tr>
</table>

##### 3.4.3 Superintendência técnico científica do Jardim Botânico (SUTEC)
<table style="width:100%">
  <tr>
    <td><b>Representantes</b></td>
    <td>Vânia Araújo Soares<br>Ana Luiza Rios Caldas</td>
  </tr>
  <tr>
    <td><b>Descrição</b></td>
    <td>Colaboradores que trabalham com o objetivo de promover a conscientização ambiental, divulgando conhecimento sobre o cerrado e frisando a importância da preservação desse bioma, promovendo o lazer e a educação ambiental, além de promoverem pesquisas e a criação de novas tecnologias.</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Cliente especialista em botânica.</td>
  </tr>
  <tr>
    <td><b>Responsabilidades</b></td>
    <td>Designar os principais requisitos e as informações educativas contidas na aplicação.</td>
  </tr>
  <tr>
    <td><b>Critérios de Sucesso</b></td>
    <td>Aumento da quantidade de visitantes, de modo que o interesse pelas informações aumente assim como o índice de retorno ao JBB.</td>
  </tr>
  <tr>
    <td><b>Envolvimento</b></td>
    <td>Alto.</td>
  </tr>
  <tr>
    <td><b>Comentários/Problemas</b></td>
    <td>Solicitação de funcionalidades do aplicativo que estejam além do conhecimento técnico dos desenvolvedores.</td>
  </tr>
</table>

#### 3.5  Perfis dos Usuários
##### 3.5.1 Visitantes
<table style="width:100%">
  <tr>
    <td><b>Representantes</b></td>
    <td>Visitantes</td>
  </tr>
  <tr>
    <td><b>Descrição</b></td>
    <td>Pessoa que vai ao Jardim Botânico de Brasília.</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Usuário Informal.</td>
  </tr>
  <tr>
    <td><b>Responsabilidades</b></td>
    <td>Acessar a aplicação e explorar o local.</td>
  </tr>
  <tr>
    <td><b>Critérios de Sucesso</b></td>
    <td>Aumento do conhecimento sobre a biodiversidade do cerrado e interesse em realizar mais visitas ao JBB.</td>
  </tr>
  <tr>
    <td><b>Envolvimento</b></td>
    <td>Baixo.</td>
  </tr>
  <tr>
    <td><b>Comentários/Problemas</b></td>
    <td>Usuário que já fez alguma vez a trilha ou que conhece a localização de todos elementos, devido a um número limitado destes.</td>
  </tr>
</table>

####  3.6 Principais Necessidades dos Usuários ou dos Envolvidos
<table style="width:100%">
  <tr>
    <td><b>Necessidade</b></td>
    <td><b>Prioridade</b></td>
    <td><b>Preocupações</b></td>
    <td><b>Solução Proposta</b></td>
    <td><b>Solução Atual</b></td>
  </tr>
    <tr>
    <td>Aprender sobre o cerrado durante a visita.</td>
    <td>Alta.</td>
    <td>As informações serem passadas de forma simples e clara ao usuário sem perder seu valor agregado.</td>
    <td>Apresentar as informações sobre o ambiente de forma fácil e interativa.</td>
    <td>Ter presente um guia para instruir sobre os aspectos do cerrado.</td>
  </tr>
    <tr>
    <td>Incentivar o retorno dos visitantes ao JBB.</td>
    <td>Alta.</td>
    <td>Perda do interesse do local por parte dos visitantes após determinada visita.</td>
    <td>Apresentar diferentes informações de acordo com o período do ano.</td>
    <td>Os colaboradores sempre enfatizam ao final das visitas que não foi exposta toda a informação do JBB, além de fazer convites para visitas aos finais de semana.</td>
  </tr>
</table>

#### 3.7  Alternativas e Concorrência
##### 3.7.1 Métodos tradicionais de aprendizado
<p align="justify">Por diversos fatores, alguns visitantes podem preferir optar por um método mais tradicional de instrução como: cartazes, placas e o próprio guia do JBB como fontes únicas de informação sobre a biodiversidade do Jardim Botânico de Brasília, descartando o uso do aplicativo.

##### 3.7.2 Jardim Botânico da Madeira
<p align="justify">O Jardim Botânico da Madeira é um jardim botânico português, localizado na cidade do Funchal, Madeira, que possui uma aplicativo para dispositivos mobile. O objetivo da aplicação é disponibilizar informações gerais sobre o local para os visitantes, de forma que o utilizador do aplicativo possa usufruir de funcionalidades como: localizar pontos de interesse para visitação e, semelhante ao nosso *software*, leitura dos códigos QR, existentes nas placas de identificação das plantas, mostrando informações de destaque desses mesmos pontos de leitura.

<br>
### 4. Visão Geral do Produto
#### 4.1. Perspectiva do Produto
<p align="justify">O sistema irá oferecer uma forma alternativa para a exploração e visitação da Trilha da Nascente do Córrego Cabeça de Veado, além de fornecer uma maneira mais interativa para que os visitantes aprendam sobre a vegetação local. Isto é feito utilizando-se de duas interfaces principais: o Modo Aventura, que utiliza dos elementos de maior destaque presentes no JBB para guiar o usuário durante uma trilha pelo cerrado, e o Modo Explorador, que instiga o visitante a vasculhar todo o ambiente de maneira a completar todos os livros existentes no Almanaque. A medida que o usuário interage com o ambiente, em qualquer um dos modos,  a energia disponível para registrar elementos vai se esgotando, sendo necessário esperar um determinado intervalo de tempo ou responder algumas perguntas para recarregá-lá.
#### 4.2. Resumo dos Recursos

|Benefícios para o cliente| Recursos de suporte|
|:-------------------:|:-----------:|
|Uma maior interação dos visitantes com os elementos mais importantes do JBB| Realização da Trilha da Nascente do Córrego Cabeça de Veado do JBB com a utilização do Modo Explorador.|    
|Organização e padronização de informações sobre elementos do JBB|Implementação de um Almanaque, onde serão salvas informações sobre os elementos registrados pelo usuário.|
|Incentivo ao retorno dos visitantes|Divisão do Almanaque em vários livros com diversos períodos, além da impossibilidade de ser completo em uma só visita.|

<br>
### 5. Recursos do Produto
* <p align="justify">Modo Explorador, onde o usuário caminha pelo ambiente a procura de elementos para armazenar em seu Almanaque.  
* <p align="justify">Modo Aventura, no qual o usuário segue o percurso da Trilha da Nascente do Córrego Cabeça de Veado a fim de realizar algumas missões e para isso ele conta com a ajuda de um professor virtual.  
* <p align="justify">O usuário pode responder perguntas a cerca dos conteúdos apresentados para obter mais energia.
* <p align="justify">A energia é um recurso utilizado dentro do jogo para que os elementos possam ser registrados no Almanaque, sendo que cada vez que o usuário tenta registrar um elemento, parte dela é usada.  
* <p align="justify">O usuário ganhará conquistas de acordo com ações especiais realizadas dentro do jogo.  
* <p align="justify">O usuário pode registrar fotos de momentos durante sua exploração, que substitui a ilustração padrão do elemento pela imagem capturada, de maneira que o almanaque de cada usuário seja diferente.  
* <p align="justify">*Ranking* comparativo de pontuações entre usuários, que será depende do modo explorador e da quantidade de elementos registrados no almanaque.

<br>
### 6. Restrições
####6.1 Restrições de Design
<p align="justify">Animações altamente elaboradas em _3D_ não podem ser utilizadas em grande escala no _software_, devido a diversos fatores relevantes, como: uso de bateria, conhecimento técnico dos desenvolvedores e uso excessivo memória do aparelho. Além disso, é um requisito do cliente que o aplicativo não retenha o usuário de forma continua durante o trajeto da trilha, para que este interaja com o ambiente.

####6.2 Restrições Externas
<p align="justify">A leitura do _QR Code_, que é um fator determinante para o bom funcionamento da aplicação, é afetada diretamente por fatores externos, como: variações de luz e sombra no momento da leitura, possível estado do código por conta dos cuidados para com ele e acessibilidade. Além disso, é importante perceber que o Missão Nascente não irá funcionar em todo o território do Jardim Botânico de Brasília, por questões de segurança e de interesse pessoal do cliente.

####6.3 Restrições de Implementação
<p align="justify">O sistema será desenvolvido na linguagem _Java_, utilizando um kit de desenvolvimento _Android_. Além disso, o modelo arquitetural será o _MVC (Model - View - Controller)_. Outro fator delimitante é a, baixa perícia técnica da equipe de desenvolvedores.

<br>
### 7. Faixas de Qualidade
####7.1 Requisitos do Sistema
<p align="justify">O _software_ deve ser acessado de forma eficiente e estável por qualquer dispositivo móvel que possua o sistema operacional _Android_ e com a versão 4.4(_KitKat_) ou superior. Sem prejudicar  outros processos e funcionalidades do celular durante a execução do Missão Nascente.

####7.2 Requisito de _Design_
<p align="justify">O sistema deverá possuir um _design_ gráfico agradável e intuitivo para que possa ser utilizado por qualquer usuário interessado, de modo que as interfaces sejam fluidas e de fácil compreensão, não comprometendo, dessa forma, a usabilidade da aplicação por diversos usuários distintos.	 

####7.3 Requisito de Portabilidade 
<p align="justify">O sistema será  responsivo, podendo ser apresentado de forma robusta e tolerante a falhas de portabilidade em diversos aparelhos _Android_.

####7.4 Requisito de Confiabilidade
<p align="justify">As informações transmitidas pela aplicação serão concretas e totalmente confiáveis, visto que o Missão Nascente tem um objetivo didático bastante acentuado. Assim, a própria cliente, que é a principal detentora do conhecimento sobre as informações transmitidas, garante a robustez destes, reforçando a confiança no uso tolerante a falhas informativas relacionadas a aplicação. 

####7.5 Requisito de Desempenho
<p align="justify">O sistema deve obter as informações de um elemento da trilha em um tempo abaixo de cinco segundos, possibilitando ao usuário uma interação constante com o ambiente, ao mesmo tempo que conquista informações de modo eficiente e com a menor perda de tempo possível.