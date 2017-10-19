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
   
   "**![Apache_maven_pagina_inicial_de_download.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/Apache_maven_pagina_inicial_de_download.png)**"
   
  Iremos selecionar o servidor do qual desejamos realizar o download(Obs: você pode baixar de qualquer servidor sem problemas porém recomendamos que escolha o servidor mais próximo a sua localidade).

   "**![escolhendo_o_servidor_mais_proximo_para_baixar_maven.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/escolhendo_o_servidor_mais_proximo_para_baixar_maven.png)**"

  Então agora que estamos na pagina certa de download iremos fazer o download dos binários e do source code ou simplesmente src. 

   "**![baixando_maven_binarios_e_fonts.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/baixando_maven_binarios_e_fonts.png)**"

  Com o download concluído nós seguiremos com o tutorial é importante que você esteja prestado muita atenção.

----

 ## Organização

 Com o download já concluído localize os arquivos zipados do maven (provavelmente estarão na pasta download).

  "**![maven_arquivos_zipados_pasta_download.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/maven_arquivos_zipados_pasta_download.png)**"

  Recorte (ctrl+x) os dois arquivos zipados da pasta de download e os cole (ctrl+v) para o usuário publico. 

   "**![binarios_e_fonts_na_pasta_de_usuario_publico_apache_maven.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/binarios_e_fonts_na_pasta_de_usuario_publico_apache_maven.png)**"

  Recomendamos que crie uma pasta com o nome maven e arraste os dois arquivos zipados para dentro dela.

   "**![arquivos_arrastados_para_dentro_da_pasta_maven.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/arquivos_arrastados_para_dentro_da_pasta_maven.png)**"

  Neste primeiro momento iremos descompactar apenas os binários, clique com o botão direito do mouse sobre os binários e depois clique em **extract Here**.

   "**![descompactando_os_binarios_apache_mvn_pasta_publica.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/descompactando_os_binarios_apache_mvn_pasta_publica.png)**"

  Então a seguinte pasta irá surgir descompactada. 

   "**![pasta_extraida_apache_maven_binarios_zip.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/pasta_extraida_apache_maven_binarios_zip.png)**"

  Agora com os binários descompactados no local correto podemos prosseguir no tutorial, boa leitura.

----

## configurando as variáveis path's

  Agora iremos configurar as variáveis **path**, estas variáveis são do sistema que configuramos para facilitar o uso de ferramentas no nosso dia a dia, o **maven** precisa ter suas **path's** configuradas de maneira adequada para proporcionar a nós mais produtividade.

  Primeiro iremos copiar a pasta maven que descompactamos para o caminho padrão de nossos programas, vá até a pasta no caminho C:\User\publico\maven\{aqui vai o nome da pasta maven que você descompactou}, copie toda a pasta descompactada para dentro do caminho C:\arquivos de programas\  , deste modo a pasta maven ficara no mesmo nível da pasta java confira na imagem abaixo como tudo deve ficar ao final do procedimento: 
   "**![como_o_maven_deve_ficar_no_disco_local_c.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/como_o_maven_deve_ficar_no_disco_local_c.png)**"
  
  Agora que o maven esta na pasta que precisamos iremos começar a configurar as path's.

  Abra o painel de sistema __windows + pause break__

   "**![painel_de_sistema.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/painel_de_sistema.png)**"

  Clique em Configurações avançadas do sistema.

   "**![configuracoes_avancadas_do_sistema.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/configuracoes_avancadas_do_sistema.png)**"

  Então irá abrir a aba de propriedades do sistema.

   "**![propriedades_do_sistema.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/propriedades_do_sistema.png)**"

  Clique em variáveis de ambiente. 

   "**![clique_em_variaveis_de_ambiente.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/clique_em_variaveis_de_ambiente.png)**"*"

  Então irá abrir a tela de variáveis de ambiente.

   "**![janela_de_vairaveis_de_ambiente.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/janela_de_vairaveis_de_ambiente.png)**"

  Clique em ***Novo***

   "**![janela_variaveis_de_ambiente_clique_em_novo.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/janela_variaveis_de_ambiente_clique_em_novo.png)**"

  Então abrirá a tela para ser criada uma nova variável **path**.

   "**![janela_nova_variavel_de_ambiente.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/janela_nova_variavel_de_ambiente.png)**" 

  Então no campo **Nome da variável** preencha o nome como "M2_HOME" já no campo **Valor da variável** preencha o valor com o caminho da pasta maven no disco local C, se você esta seguindo o tutorial fielmente o valor devera ser C:\Program Files\{nome da pasta maven no disco c}, confira o exemplo na imagem abaixo.

   "**![variavel_m2_home_configurada_corretamente.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variavel_m2_home_configurada_corretamente.png)**"

  Clique em Ok.

   "**![variavel_m2_home_configurada_corretamente_clique_em_ok.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variavel_m2_home_configurada_corretamente_clique_em_ok.png)**"

 Clique em ***Novo***

   "**![janela_variaveis_de_ambiente_clique_em_novo.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/janela_variaveis_de_ambiente_clique_em_novo.png)**"

  Então abrirá a tela para ser criada uma nova variável **path**.

   "**![janela_nova_variavel_de_ambiente.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/janela_nova_variavel_de_ambiente.png)**" 

 Então no campo **Nome da variável** preencha o nome como "M2" já no campo **Valor da variável** preencha o valor com "%M2_HOME%\bin" confira o exemplo na imagem abaixo.

   "**![variavel_m2_configurada_corretamente.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variavel_m2_configurada_corretamente.png)**"

  Clique em Ok.

   "**![variavel_m2_configurada_corretamente_clique_em_ok.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variavel_m2_configurada_corretamente_clique_em_ok.png)**"

 Clique em ***Novo***

   "**![janela_variaveis_de_ambiente_clique_em_novo.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/janela_variaveis_de_ambiente_clique_em_novo.png)**"

  Então abrirá a tela para ser criada uma nova variável **path**.

   "**![janela_nova_variavel_de_ambiente.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/janela_nova_variavel_de_ambiente.png)**" 

 Então no campo **Nome da variável** preencha o nome como "MAVEN_OPTS" já no campo **Valor da variável** preencha o valor com "-Dfile.encoding=UTF-8" confira o exemplo na imagem abaixo.

   "**![variavel_maven_opts_configurada_corretamente.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variavel_maven_opts_configurada_corretamente.png)**"

  Clique em Ok.

   "**![variavel_maven_opts_configurada_corretamente_clique_em_ok.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variavel_maven_opts_configurada_corretamente_clique_em_ok.png)**"

  No grid "variáveis do sistema" iremos selecionar a variável path (obs: caso ainda não exista crie uma):

   "**![variavel_path_selecionada.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variavel_path_selecionada.png)**"

  Clique em editar:

   "**![variavel_path_selecionada_clique_em_editar.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variavel_path_selecionada_clique_em_editar.png)**"

  Então sera aberta a tela de edição:

   "**![variavel_path_tela_de_edicao.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variavel_path_tela_de_edicao.png)**"

  No campo "valor da variável" navegue até o final dos valores nela escritos caso o ultimo caractere do "valor 
  da variável" não seja um ";" adicione o ";" e então comece a escrever após ele, digite os seguintes valores 
  "%M2%\bin;", veja o exemplo abaixo.

   "**![variavel_path_com_valor_M2_ja_adicionado.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variavel_path_com_valor_M2_ja_adicionado.png)**"

  Então clique em "OK" para salvar a configuração da sua "path".

   "**![variavel_path_com_valor_M2_ja_adicionado_clique_em_ok.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variavel_path_com_valor_M2_ja_adicionado_clique_em_ok.png)**"

  Então Clique em "OK" para sair.

   "**![variaveis_de_ambiente_clique_em_ok.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variaveis_de_ambiente_clique_em_ok.png)**"

  Então Clique em "OK" para sair.

   "**![propriedades_do_sistema_clique_em_ok.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/propriedades_do_sistema_clique_em_ok.png)**"

  Então Clique em "x" para fechar o "Panela de Sistema".

   "**![painel_de_sistema_click_em_fechar.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/painel_de_sistema_click_em_fechar.png)**"

----

 ### Iniciando teste de configuração

  Agora iniciar o teste para verificarmos se nosso ambiente java está devidamente configurado.

  1° Passo: Abra o menu iniciar :

   "**![menu_iniciar_windows.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/menu_iniciar_windows.png)**"

  Na barra de pesquisa digite "CMD" e então Clique no "CMD". 

   "**![menu_aberto_digitando_e_abrindo_cmd.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/menu_aberto_digitando_e_abrindo_cmd.png)**"

  Então ira abir o Prompt de comandos do Windows.

   "**![prompt_de_comandos_aberto.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/prompt_de_comandos_aberto.png)**"

  2° Passo: Digite no CMD "javac - version" a seguinte mensagem devera ser exibida , " java version '{a versão do java que 
  você instalou}' ":

   "**![teste_javac_cmd.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/teste_javac_cmd.png)**"
   
  3° Passo: Digite no CMD "java -version" a seguinte mensagem devera ser exibida , "java version "a versão que você 
  instalou" Java(TM) SE Runtime Environment (build a versão que você instalou)
          Java HotSpot(TM) Client VM (build 25.numero da release-b01, mixed mode, sharing)":

   "**![teste_java_cmd.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/teste_java_cmd.png)**"

  Caso você tenha tido sucesso até aqui parabéns o java foi instalado com sucesso em sua máquina.

----
-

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