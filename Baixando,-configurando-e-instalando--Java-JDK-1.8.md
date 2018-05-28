
***
# Configurando ambiente de desenvolvimento (JDK)

## Introdução

 Java é uma linguagem de programação orientada a objetos que utiliza os conceitos de maquina virtual (JVM) e bytecode para gerar códigos 100% portáveis, dado sua robustez e segurança entre outros vários atributos java conquistou o mercado e atualmente é a linguagem mais utilizada nas mais variadas aplicações.

## Iniciando as configurações

 ### Download

  Para ir direto a página de download do Kit Java clique neste link : 
  
  * [__java JDK download__](http://www.oracle.com/technetwork/pt/java/javase/downloads/index.html)

  1° Passo : Estando na página de download que deverá ser parecida com a da imagem abaixo:


![imagem_da_pagina_de_dowload_Java_JDK.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/imagem_da_pagina_de_dowload_Java_JDK.png)

_____

 2° Passo : Selecione o download do kit Java Platform (JDK) 8u111 / 8u112:


![selecionar_aqui_o_botao_download_JDK.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/selecionar_aqui_o_botao_download_JDK.png)

____

 3° Passo : Então está página ou uma semelhante a está ira carregar:


![pagina_optional_para_downloads.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/pagina_optional_para_downloads.png)

____

 4° Passo : Na primeira tabela da página com as versões dos JDK'S você irá aceitar os termos da licença 'Accept License Agreement':

(Obs: as releases se atualizam constantemente a deste tutorial e a 144 mas você poderá baixar qualquer versão do JDK java 8, **__desde que a versão seja compatível com seus sistema operacional consulte sua versão e modelo de sistema operacional antes de prosseguir__**)


![aceito_os_termos_da_oracle_software_JDK.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/aceito_os_termos_da_oracle_software_JDK.png)

____

 5° Passo :  Com os termos aceitos você deverá selecionar o quite correspondente a seu sistema operacional windows, linux, etc. 32 ou 64 bits, eu estarei utilizando  o JDK 32 pois é compatível com a minha máquina:


![Download_java_JDK_32_para_windows.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/Download_java_JDK_32_para_windows.png)

____
----

 ### Instalação
 
  1° Passo: localize o .exe do java que você baixou (__provavelmente estará na pasta Downloads__):


![exe_do_java_jdk_pasta_de_dowloads.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/exe_do_java_jdk_pasta_de_dowloads.png)

____

  2° Passo: Recorte o .exe para a pasta de usuário público de seu computador, na pasta de usuário publico crie uma 
  pasta chamada java e cole o .exe dentro desta pasta, isso ajuda na organização do seu ambiente de trabalho:


![exe_do_java_jdk_pasta_usuario_publico_pasta_java.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/exe_do_java_jdk_pasta_usuario_publico_pasta_java.png)

____

  3° Passo: Clique com o botão direito do mouse sobre o .exe do java e o execute como administrador:
 
  
![exe_do_java_jdk_executando_como_adm.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/exe_do_java_jdk_executando_como_adm.png)

____

  4° Passo: A pagina inicial do instalador JDK ira carregar Clique em next:


![instalador_JDK_pagina_inicial.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/instalador_JDK_pagina_inicial.png)

____

  5° Passo: Então iram aparecer algumas features opcionais não iremos mexer em nenhuma delas pois queremos utilizar todos os recursos da ferramenta , clique em next:


![instalador_JDK_pagina_features.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/instalador_JDK_pagina_features.png)
 
____

  6° Passo: Nesta parte da instalação e nos dada a opção de alterar o local da instalação por padrão sempre colocaremos em C:\Program Files\Java\{versão do java este ultimo nível das pastas e geralmente o nome com o numero da versão que estará sendo instalada em sua máquina} (geralmente não precisamos setar este caminho ele e um caminho padrão) clique em próximo:


![instalador_JDK_pagina_caminho_da_instalacao.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/instalador_JDK_pagina_caminho_da_instalacao.png)

____

  7° Passo: Nesta parte você precisara aguardar o carregamento, java pode levar uma relevante quantidade de tempo para ser instalado quando a instalação for finalizada com sucesso aparecera a tela da imagem abaixo você pode simplesmente fechar esta tela:


![instalador_JDK_pagina_de_sucesso_na_instalacao.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/instalador_JDK_pagina_de_sucesso_na_instalacao.png)

____
----

 ### Adicionando Java as variáveis de ambiente

  Sempre ouvimos falar que é essencial configurar as variáveis de ambiente para alguns programas, mas O que e variável de ambiente?. E para que servem essas tais variáveis ?. 

  irei responder estas questões de forma resumida, variável de ambiente nada mais é do que uma variável que geralmente contém informações sobre o sistema, como caminhos de diretórios específicos, caminhos para executáveis, caminhos para binários, preferências do utilizador etc. elas são muito utilizadas para optimizar nossas tarefas do dia-a-dia ao tornar bem mais acessíveis recursos que usamos com demasiada frequência. 

  Ao termino desta configuração de variáveis 'path' seremos capazes de chamar comandos Java de qualquer parte do nosso disco.

  Vamos ao passo a passo.

  1° Passo: abra o 'Painel do Sistema' (*dica Acione as teclas "**windows+pause/break**"*): 


![painel_de_sistema.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/painel_de_sistema.png)

_____

  2° Passo: Clique em "configurações avançadas do sistema":
   

![configuracoes_avancadas_do_sistema.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/configuracoes_avancadas_do_sistema.png)

  Então se abrira Abrira a janela de "propriedades do sistema":


![propriedades_do_sistema.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/propriedades_do_sistema.png)

____

  3° Passo: Click em "variáveis de ambiente":


![clique_em_variaveis_de_ambiente.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/clique_em_variaveis_de_ambiente.png)

  Então se abria uma pequena janela para a configurações das variáveis:


![janela_de_vairaveis_de_ambiente.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/janela_de_vairaveis_de_ambiente.png)

____

  4° Passo: No grid "variáveis do sistema" clique em "novo":


![janela_variaveis_de_ambiente_clique_em_novo.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/janela_variaveis_de_ambiente_clique_em_novo.png)
  

  Então sera aberta a janela para criação de uma nova variável:
   

![janela_nova_variavel_de_ambiente.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/janela_nova_variavel_de_ambiente.png)
  
____

  5° Passo: No campo "nome da variável" Iremos colocar "JAVA_HOME", no campo "valor da variável"  você ira colocar o caminho da instalação do seu jdk (Obs: se você esta seguindo todo nosso tutorial até aqui o caminho da instalação será em C:\Program Files\Java\{versão do java este ultimo nível das pastas e geralmente o nome com o numero da versão que estará sendo instalada em sua máquina}) o meu ficou assim:


![java_home.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/java_home.png)


   Então clique em "ok" para salvar sua variável de sistema:


![java_home_clique_em_ok.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/java_home_clique_em_ok.png)

____

  6° Passo: No grid "variáveis do sistema" iremos selecionar a variável path (obs: caso ainda não exista crie uma):


![variavel_path_selecionada.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variavel_path_selecionada.png)


  Clique em editar:


![variavel_path_selecionada_clique_em_editar.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variavel_path_selecionada_clique_em_editar.png)


  Então sera aberta a tela de edição:


![variavel_path_tela_de_edicao.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variavel_path_tela_de_edicao.png)

____

  7° Passo: No campo "valor da variável" navegue até o final dos valores nela escritos caso o ultimo caractere do "valor 
  da variável" não seja um ";" adicione o ";" e então comece a escrever após ele, digite os seguintes valores 
  "%JAVA_HOME%\bin;%JAVA_HOME%\lib;" , após digitado deverá ficar como na imagem abaixo.


![variavel_path_com_valores_java_ja_adicionados.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variavel_path_com_valores_java_ja_adicionados.png)


  Então clique em "OK" para salvar a configuração da sua "path".


![variavel_path_com_valores_java_ja_adicionados_clique_em_ok.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variavel_path_com_valores_java_ja_adicionados_clique_em_ok.png)


  Então Clique em "OK" para sair.


![variaveis_de_ambiente_clique_em_ok.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/variaveis_de_ambiente_clique_em_ok.png)


  Então Clique em "OK" para sair.


![propriedades_do_sistema_clique_em_ok.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/propriedades_do_sistema_clique_em_ok.png)


  Então Clique em "x" para fechar o "Panela de Sistema".


![painel_de_sistema_click_em_fechar.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/painel_de_sistema_click_em_fechar.png)

____
----

 ### Iniciando teste de configuração

  Agora iniciar o teste para verificarmos se nosso ambiente java está devidamente configurado.

  1° Passo: Abra o menu iniciar :


![menu_iniciar_windows.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/menu_iniciar_windows.png)


  Na barra de pesquisa digite "CMD" e então Clique no "CMD". 


![menu_aberto_digitando_e_abrindo_cmd.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/menu_aberto_digitando_e_abrindo_cmd.png)


  Então ira abir o Prompt de comandos do Windows.


![prompt_de_comandos_aberto.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/prompt_de_comandos_aberto.png)

____

  2° Passo: Digite no CMD( Prompt de comandos ) "javac - version" a seguinte mensagem devera ser exibida , " java version '{a versão do java que 
  você instalou}' ":


![teste_javac_cmd.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/teste_javac_cmd.png)
   
____

  3° Passo: Digite no CMD( Prompt de comandos ) "java -version" a seguinte mensagem devera ser exibida , "java version "a versão que você 
  instalou" Java(TM) SE Runtime Environment (build a versão que você instalou)
          Java HotSpot(TM) Client VM (build 25.numero da release-b01, mixed mode, sharing)":


![teste_java_cmd.png](https://github.com/OpenBDT/ImageDataBaseRepository/blob/master/teste_java_cmd.png)

____


  Caso você tenha tido sucesso até aqui parabéns o java foi instalado com sucesso em sua máquina.

  Obs: Em alguns casos a mensagem ilustrada na imagem acima poderá não aparecer caso isso ocorra feche o Prompt de comandos espere alguns segundos então reabra o Prompt de comandos e digite novamente no CMD (Prompt de comandos) "java -version" e caso tenha configurado tudo conforme descrito em nosso passo a passo a mensagem ilustrada na imagem acima devera ser exibida.     

----
----