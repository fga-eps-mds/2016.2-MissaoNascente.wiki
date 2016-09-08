### Histórico de Revisões

| Data      | Versão | Descrição     | Autor   |
|:---------:|:------:|:-------------:|:-------:|
|07/09/2016 |  0.5   | Introdução e Processo de Qualidade | Sabryna |
|07/09/2016 |  0.8  | Frequência de análise e ferramentas | Sabryna

### 1. Introdução

Segundo o PMBOK, o gerenciamento de qualidade tem como objetivo conduzir um projeto de maneira que seja satisfeito às necessidades para a quais foi concebido. Assim sendo, a qualidade de um projeto é um fator primordial e por isso deve ser contínua. Logo, este documento tem por objetivo descrever o planejamento e gerenciamento de qualidade que irá ocorrer durante a execução do NOMEDOAPP.

### 2. Processo de qualidade

Para o presente projeto, a qualidade foi centrada em dois principais pilares: artefatos e o produto. Abaixo é definido o processo para cada um, demonstrando como é feito o acompanhamento de ambos para que se tenha a acurácia desejada.  

#### 2.1 Qualidade dos Artefatos

Para garantir qualidade dos artefatos produzidos durante o projeto, foram definidas a seguintes atividades:

![artefatos](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/imagens/Qualidade.png)

**Produzir Artefatos:** Esta atividade consiste na elaboração dos Planos de Gerenciamento, feitos pela equipe de gestão, bem como, Documento de Visão, Documento de Arquitetura e os demais artefatos do RUP elaborados pela equipe de desenvolvimento. Para que ambos artefatos sejam coerentes, eles devem ser baseados em modelos definidos pela IBM, no caso dos artefatos do RUP, e nas sugestões de tópicos do PMBOK, no caso dos planos de gerência.

**Verificar Qualidade:** Esta atividade consiste na revisão dos artefatos produzidos, sendo de responsabilidade da equipe de gerenciamento e dos _coaches_. A revisão é a principal ferramenta que garante a qualidade dos artefatos, pois é feita por pessoas que já o produziram e conseguem nortear possíveis erros.

**Propor Melhorias:** Após a verificação do estado dos artefatos, caso seja necessário, serão feitas propostas de melhorias para o que foi produzido.

#### 2.2 Qualidade do Código

A fim de garantir a qualidade no software produzido, foi elaborado o seguinte processo de validação:

![codigo](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/imagens/Medicao.png)

**Realizar Medição**: Esta atividade consiste em coletar as métricas com relação ao código, utilizando uma ferramenta que proporcione a análise estática de como se está evoluindo ou regredindo em qualidade.

**Elaborar Relatório:** Esta atividade consiste em documentar as métricas obtidas para que possa ser observado parâmetros que auxiliem na revisão da qualidade do código.

**Revisar Código:** Esta atividade é de responsabilidade da equipe de gestão e consiste em revisar os códigos produzidos. Como determinado no Plano de Configuração de Software, todos os códigos passarão pela política de aprovação, determinada no respectivo plano.

**Propor Melhorias:** Esta atividade consiste na proposta de melhoria para o código, baseada nas métricas coletadas e no código produzido.

### 3. Frequência da análise de qualidade

A avaliação da qualidade dos artefatos será feita sempre que o documento estiver finalizado, a partir da sinalização de quem o construiu. Por outro lado o código será avaliado ao final da iteração, mas vale ressaltar que a atividade de _“Revisar Código”_, descrita no processo, poderá acontecer antes do final da iteração.

### 4. Ferramentas

As principal ferramenta que vai auxiliar na inspeção da qualidade do código é o _Mezuro_, que por sua vez tem como suporta diversas métricas definidas por outros coletores de métricas, como o _Analizo_, o _CheckStyle_ e o _CVDAnalY_, que possuem medições precisas e consolidadas no meio da produção de software de qualidade. Além do mais, a escolha do _Mezuro_ foi feita pelo fato da facilidade de uso, sendo que as configurações necessárias para a coleta das métricas são simples.

Entretanto, a utilização de outras ferramentas não estão descartadas, já que qualidade de um bom produto de software não está limitada a um código de qualidade. Por isso, visa-se utilizar as próprias ferramentas de auxílio e _plugins_ da IDE utilizada, no caso, o _Android Studio_, para que seja feita uma análise além do código, analisando questões de linguagem, de execução dos testes que serão desenvolvidos, entre outras questões que melhorem a visão da qualidade no produto.
