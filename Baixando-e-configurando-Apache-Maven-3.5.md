# Configurando o Apache maven 

----

 ## Introdução ao maven

  Neste tutorial iremos configurar o __apache Maven__. O __Apache Maven__ serve para a realização de varias tarefas podemos fazer desde o building de projetos ate gerenciamento de dependências, construção de padrões de projetos etc.

  Vamos antes de iniciar as configurações entender o que é __Apache Maven__ e o porque utilizarmos.

  __Apache Maven__ é uma ferramenta de gerenciamento de dependências e ciclos de vida do projeto de software, a ferramenta visa facilitar a compilação do código, o empacotamento (JAR, WAR, EAR, …), a execução de testes e etc.
  
  Como podemos ver e uma ferramenta muito potente e bem completa é agora iremos aprender a baixá-la e configurá-la em nossa máquina.

----

 ## Download

  Clique em [**download do maven**](https://maven.apache.org/download.cgi) para ir à página inicial de download do __Maven__.

  Página inicial de download do maven:
   
   "**![Apache_maven_pagina_inicial_de_download.png](Apache_maven_pagina_inicial_de_download.png)**"
   
  Iremos selecionar o servidor do qual desejamos realizar o download(Obs: você pode baixar de qualquer servidor sem problemas porém recomendamos que escolha o servidor mais próximo a sua localidade).

   "**![escolhendo_o_servidor_mais_proximo_para_baixar_maven.png](escolhendo_o_servidor_mais_proximo_para_baixar_maven.png)**"

  Então agora que estamos na pagina certa de download iremos fazer o download dos binários e do source code ou simplesmente src. 

   "**![baixando_maven_binarios_e_fonts.png](baixando_maven_binarios_e_fonts.png)**"

  Com o download concluído nós seguiremos com o tutorial é importante que você esteja prestado muita atenção.

----

 ## Organização

 Com o download já concluído localize os arquivos zipados do maven (provavelmente estarão na pasta download).

  "**![maven_arquivos_zipados_pasta_download.png](maven_arquivos_zipados_pasta_download.png)**"

  Recorte os dois arquivos zipados da pasta de download e os mova para o usuário publico. 

   "**![05 binarios e fonts na pasta de usuario publico.png](https://bitbucket.org/repo/jAo4pj/images/1764626422-05%20binarios%20e%20fonts%20na%20pasta%20de%20usuario%20publico.png)**"

  Recomendamos que crie uma pasta com o nome maven e arraste os dois arquivos zipados para dentro dela.

   "**![5.1 antes de 6 pasta .png](https://bitbucket.org/repo/jAo4pj/images/24962198-5.1%20antes%20de%206%20pasta%20.png)**"

  Neste primeiro momento iremos descompactar apenas os binários, click como o botão direito do mouse sobre os binários e depois click em **extract Here**.

   "**![06 binarios e fints na pasta maven ja clicando com o direito e extraindo aqui .png](https://bitbucket.org/repo/jAo4pj/images/748134798-06%20binarios%20e%20fints%20na%20pasta%20maven%20ja%20clicando%20com%20o%20direito%20e%20extraindo%20aqui%20.png)**"

  Então a seguinte pasta irá surgir descompactada. 

   "**![07 pasta ja extraida.png](https://bitbucket.org/repo/jAo4pj/images/3615953107-07%20pasta%20ja%20extraida.png)**"

  Agora com os binários descompactados no local correto podemos prosseguir no tutorial, boa leitura.

----

##configurando as variveis paths

  Agora iremos configurar as variáveis **path**, estas variáveis são do sistema que configuramos para facilitar o uso de ferramentas no nosso dia a dia, o **Maven** precisa ter suas **path's** configuradas de maneira adequada para proporcionar a nós mais produtividade.

  Abra o painel de sistema windows + pause break

   "**![08 pagina de sistema .png](https://bitbucket.org/repo/jAo4pj/images/1936793206-08%20pagina%20de%20sistema%20.png)**"

  clique em configurações avançadas

   "**![]()**"

  Clique em Configurações avançadas do sistema.

   "**![08.1 click em configurações avançadas do sistema .png](https://bitbucket.org/repo/jAo4pj/images/2233504765-08.1%20click%20em%20configura%C3%A7%C3%B5es%20avan%C3%A7adas%20do%20sistema%20.png)**"

  Então irá abrir a aba de propriedades do sistema.

   "**![10 tela de propriedades do sistema .png](https://bitbucket.org/repo/jAo4pj/images/2868333972-10%20tela%20de%20propriedades%20do%20sistema%20.png)**"

  Clique em variáveis de ambiente. 

   "**![11.1 click em variaveis de ambiente .png](https://bitbucket.org/repo/jAo4pj/images/290185353-11.1%20click%20em%20variaveis%20de%20ambiente%20.png)**"

  Então irá abrir a tela de variáveis de ambiente.

   "**![11.2 tela de variaveis de ambiente .png](https://bitbucket.org/repo/jAo4pj/images/1543712924-11.2%20tela%20de%20variaveis%20de%20ambiente%20.png)**"

  Clique em ***Novo***

   "**![11.3 tela de variaveis click em novo.png](https://bitbucket.org/repo/jAo4pj/images/2788938709-11.3%20tela%20de%20variaveis%20click%20em%20novo.png)**"

  Então abrirá a tela para ser criada uma nova variável **path**.

   "**![12 tela para criar uma nova path.png](https://bitbucket.org/repo/jAo4pj/images/4038079063-12%20tela%20para%20criar%20uma%20nova%20path.png)**"

  Então nos campos **Nome da variável** e **Valor da variável** escreve respectivamente **M2_HOME** e **caminho da pasta do Maven** (obs: o caminho deve estar um nível a cima da pasta *bin* para que englobe a pasta *bin* e todas as outras pastas que estão dentro da pasta  descompactada dentro da pasta *Maven*).

   "**![12.3 crie a variavel m2 home .png](https://bitbucket.org/repo/jAo4pj/images/567282156-12.3%20crie%20a%20variavel%20m2%20home%20.png)**"

  Click em Ok.

   "**![12.3.1 crie a variavel ok.png](https://bitbucket.org/repo/jAo4pj/images/1080995627-12.3.1%20crie%20a%20variavel%20ok.png)**"

  Agora Ache a variável **path** e a selecione.

   
   "**![14 select variavel path.png](https://bitbucket.org/repo/jAo4pj/images/3737387661-14%20select%20variavel%20path.png)**"

  Click em editar
 
   "**![14.4 editar.png](https://bitbucket.org/repo/jAo4pj/images/1348934657-14.4%20editar.png)**"

  No campo **valor da variável** adicione após o ultimo **;** o caminho por extenso da pasta com os descompactados do **Maven** não esqueça de adicionar o ***\bin*** e fechar tudo com **;**.

   "**![15 variavel maven com barra binaria .png](https://bitbucket.org/repo/jAo4pj/images/2327899051-15%20variavel%20maven%20com%20barra%20binaria%20.png)**"

  Click em OK

   "**![15.12 click em ok.png](https://bitbucket.org/repo/jAo4pj/images/729500880-15.12%20click%20em%20ok.png)**"

  Agora Temos o **Maven** configurado instalado e funcionando, mas será que está mesmo funcionando? Borá testar !!!

----

 ## verificando as configurações

  Clique no menu iniciar e na barra de pesquisas digite CMD

   "**![17 click no menu iniciar e na barra  de pesquisar digite cme.png](https://bitbucket.org/repo/jAo4pj/images/3101749870-17%20click%20no%20menu%20iniciar%20e%20na%20barra%20%20de%20pesquisar%20digite%20cme.png)**"

  Clique em no CMD então ira abrir o prompt de comandos do windows, então digite **mvn -version**.

   "**![24 então digite mvn - version.png](https://bitbucket.org/repo/jAo4pj/images/645371283-24%20ent%C3%A3o%20digite%20mvn%20-%20version.png)**"

  Tecle enter e devera aparecer a seguinte mensagem no console.

   "**![25 finish.png](https://bitbucket.org/repo/jAo4pj/images/3819921466-25%20finish.png)**"

  Caso a mensagem a cima tenha aparecido para você parabéns esta com tudo pronto para baixar nosso Framework. 

----
----