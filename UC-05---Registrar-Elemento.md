### 1. Informações Principais
####1. Descrição
<p align = "justify">Este caso de uso permite ao usuário ler o _QR Code_ do elemento com a câmera do celular e receber as informações correspondentes ao processamento do registro.

####2. Atores
<p align = "justify">Explorador.

###2. Fluxo de Eventos
####1. Fluxo Principal
<p align = "justify">Este fluxo é iniciado no momento em que o usuário toca o botão correspondente ao registro de elemento. 

 1. <p align = "justify">O usuário toca o botão.
 2. <p align = "justify">A câmera é aberta no modo leitura de _QR Code_.
 3. <p align = "justify">O usuário registra o elemento. [FA01]
 4. <p align = "justify">A tela de resumo das informações do elemento registrado é aberta.
 5. <p align = "justify">O Usuário toca o botão de confirmação.
 6. <p align = "justify">O usuário é redirecionado para o Menu Principal novamente.
 7. <p align = "justify">O caso de uso é encerrado.

####2. Fluxos Alternativos
[FA01] - Este fluxo é iniciado quando o usuário registra um mesmo elemento mais de uma vez.
      
 1. <p align = "justify">Abre-se uma tela informando ao usuário que o elemento já foi registrado.
 2. <p align = "justify">O Usuário toca o botão de confirmação.
 3. <p align = "justify">O usuário é redirecionado para o Menu Principal novamente.
 4. <p align = "justify">O caso de uso é encerrado.

###3. Condições Prévias
 1. **Manter Usuário**
<p align = "justify">Para poder registrar o elemento, o usuário deve ter realizado login no sistema.

###4. Condições Posteriores
<p align = "justify">Após registrar o elemento, o usuário pode retornar ao Menu Principal novamente.

[Voltar ao início](https://github.com/fga-gpp-mds/2016.2-Jardim-Botanico-Mobile/wiki/Especificações-de-Casos-de-Uso)