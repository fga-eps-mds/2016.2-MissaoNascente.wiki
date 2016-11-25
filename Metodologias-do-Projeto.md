## _Scrum_

### Papéis

<p align = "justify"> Os papéis desempenhados durante o projeto foram os de: _Scrum Master_, _Product Owner_ e _Development_. Na tabela abaixo estão descritas as funções de cada papel na execução deste projeto.

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:0px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:0px;overflow:hidden;word-break:normal;}
.tg .tg-30rh{font-style:italic;text-align:center}
.tg .tg-5frq{font-style:italic;text-align:center;vertical-align:top}
.tg .tg-yw4l{vertical-align:top}
</style>
<table class="tg">
  <tr>
    <th class="tg-30rh">Scrum Master</th>
    <th class="tg-5frq">Product Owner (PO)</th>
    <th class="tg-5frq">Development</th>
  </tr>
  <tr>
    <td class="tg-031e">Cobrar pareamento das duplas;<br>Exigir algum tipo de planejamento da dupla;<br>Comandar os stand ups;<br>Gerenciar commits e branches;<br>Atualizar git com resumo da sprint;<br>Coletar métricas no final da sprint.</td>
    <td class="tg-yw4l">Aceitar pull request e fechar issues;<br>Conversar com as duplas de pareamento;<br>Definir critérios de aceitação;<br>Estabelecer contato com a cliente.</td>
    <td class="tg-yw4l">Desenvolver história com qualidade;<br><br>Testar funcionalidade implementada.<br></td>
  </tr>
</table>

### Reuniões Diárias

<p align = "justify"> Por questões de horários em que todos estivessem presentes na FGA, as reuniões foram previstas para acontecerem cerca de 3 vezes por semana (segunda, terça e quinta). E caso a reunião não fosse presencial, a equipe se comunicaria pelo _telegram_.

### Reunião Semanal

<p align = "justify"> Ao final de cada _sprint_ a equipe se reunia para fazer a Revisão de _Sprint_, Retrospectiva e o Planejamento da próxima _sprint_. Na Retrospectiva, a equipe conversava acerca dos pontos positivos, negativos e propostas de melhoria que deveriam ocorrer para melhor andamento do projeto. No planejamento, eram escritas as _tasks_ de cada história pela equipe, os critérios de aceitação pelo PO e logo em seguida eram divididas entre o time de _development_.

### Artefatos

<p align = "justify"> Dois artefatos foram produzidos e gerenciados pelo _Product Owner_: o _Backlog_ do Produto, que contém todas as histórias derivadas, e o _Backlog_ da _Sprint_, com as histórias planejadas para a _sprint_ atual.

### Duração das _Sprints_

<p align = "justify">Conforme solicitado na disciplina, durante as primeiras quatro semanas de desenvolvimento foram executadas quatro _sprints_ com duração de uma semana cada. Mas, vendo que a equipe estava tendo dificuldades com a dependência e complexidade das histórias em uma mesma semana de desenvolvimento, a partir da _sprint_ 4 a duração foi mudada para duas semanas.

## _Extreme programing_ (XP)

### Programação em Pares

<p align = "justify"> Uma das práticas mais utilizadas no projeto foi o pareamento, onde teve bons resultados na disseminação do conhecimento e na melhoria da qualidade do código. Durante o pareamento, os _commits_ eram revezados entre a dupla, ou seja, a cada _commit_ havia uma troca entre o piloto e observador. Vale ressaltar também que no _commit_ era colocado o _Signed off by_ de quem estava observando, garantindo desta maneira o pareamento.

### Integração Contínua

<p align = "justify">Outra prática utilizada no projeto foi a integração contínua. A integração contínua era executada automaticamente sempre que uma mudança fosse realizada e colocada no repositório oficial do _GitHub_. Essa integração era realizada pela ferramenta _Travis_, que é um ambiente _web_ que oferece a automatização da integração contínua de projetos de _software_ hospedados no _GitHub_. Na configuração da integração contínua, o _script_ que era executado é o do sistema de _build Gradle_ garantindo que não há falhas na construção da _build_ do projeto. A ferramenta oferece os históricos das _builds_ e a configuração de cada uma delas.

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/travis.png)

### Desenvolvimento Orientado a Testes

<p align = "justify"> Para as funcionalidades serem aceitas um dos critérios é que elas fossem testadas de acordo com o que a funcionalidade necessitasse, ou seja, eram feitos um ou mais tipos de testes, sendo eles testes de unidade, testes funcionais e testes de aceitação.
<p align = "justify"> Durante as primeiras _sprints_ a equipe não conseguiu uma solução para simular a câmera do aplicativo no teste de aceitação, por isto, algumas histórias foram aceitas contendo apenas os outros testes. Na _sprint_ 5 obteve-se uma solução para a simulação da câmera e passaram-se a fazer testes de aceitação de funcionalidades posteriores ao uso da câmera.

## _Kanban_

<p align = "justify">Foi utilizado o _Kanban_ para a equipe ter uma melhor visibilidade do projeto. Para facilitar esta visualização, foi usada a ferramenta _ZenHub_ conectada ao Git. Na aba de _Boards_ é possível ver o que a equipe tinha para fazer "_To Do_", o que estava sendo feito "_Doing_", o que estava pronto "_Done_" e o que havia sido aceito pelo PO, e portanto estava com issue fechada "_Closed_".

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time02-Jardim-Botanico-Mobile/imagens/kanban.png)
