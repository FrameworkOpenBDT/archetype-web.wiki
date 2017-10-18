[![seta 2 element.jpg](https://bitbucket.org/repo/jAo4pj/images/1623246559-seta%202%20element.jpg)](./Framework BDT RSI Versão 2.1)

----

# Configurando o Apache maven 

----

##Introdução ao maven

Olá, neste tutorial iremos configurar o apache **Maven**, o Framework BDD RSI necessita do **Maven** para realização do **building and execution** de nossos projetos.

Vamos antes de iniciar as configurações entender o que é **Maven** e porque o utilizamos.

**Maven** é uma ferramenta de gerenciamento de dependências e ciclos de vida do projeto de software, a ferramenta visa facilitar a compilação do código, o empacotamento (JAR, WAR, EAR, …), a execução de testes e etc.

Caso queira aprofundar seus conhecimentos em **Maven**. click [aqui](./
the incredible world of maven).

Agora que sabemos um pouco mais sobre o **Maven** vamos ao processo de download , e configuração de nosso ambiente de trabalho **Maven**.

----

## Download

Click em [download do Maven](https://maven.apache.org/download.cgi) para ir à página inicial de download do **Maven**.

Caso o link acima não funcione click [aqui](./pagina correta do maven) e veja como chegar a página correta de download.

Vamos lá agora que estamos na pagina inicial de download.

![01 pagina inicial de download.png](https://bitbucket.org/repo/jAo4pj/images/1803437994-01%20pagina%20inicial%20de%20download.png)

Iremos selecionar o servidor mais próximo do qual desejamos baixar, (obs: recomendamos que selecione servidor da unicamp caso esteja na grande são paulo ou em estados mais a oeste do pais, caso esteja no Rio de janeiro recomendamos que faça o download do servidor da NB Telecom). 

![02 escolhendo o servidor mais proximo .png](https://bitbucket.org/repo/jAo4pj/images/2809828721-02%20escolhendo%20o%20servidor%20mais%20proximo%20.png)

Então iremos fazer o download dos binários e src. 

![03 baixando os binarios e o font .png](https://bitbucket.org/repo/jAo4pj/images/3150309506-03%20baixando%20os%20binarios%20e%20o%20font%20.png)


Com o download concluído nós seguiremos com o tutorial.

----

##organização e descompactação###

Com o download já concluído localize os **.zip** do **Maven** na pasta download, caso não esteja na pasta download e você não tenha conseguido encontrá-los click aqui e veja nosso tutorial de como encontrar arquivos baixados do seu navegador.

![04 binarios e font na pasta de dowload .png](https://bitbucket.org/repo/jAo4pj/images/1849194992-04%20binarios%20e%20font%20na%20pasta%20de%20dowload%20.png)

Recorte os dois arquivos **.zip** da pasta de download e os mova para o usuário **Public**

![05 binarios e fonts na pasta de usuario publico.png](https://bitbucket.org/repo/jAo4pj/images/1764626422-05%20binarios%20e%20fonts%20na%20pasta%20de%20usuario%20publico.png)

Recomendamos que crie uma pasta com o nome **maven** e cole os arquivos **.zip** dentro (apenas para manter a organização de nossa área).

![5.1 antes de 6 pasta .png](https://bitbucket.org/repo/jAo4pj/images/24962198-5.1%20antes%20de%206%20pasta%20.png)

Neste primeiro momento iremos descompactar apenas os binários, click como o botão direito do mouse sobre os binários e depois click em **extract Here**.

![06 binarios e fints na pasta maven ja clicando com o direito e extraindo aqui .png](https://bitbucket.org/repo/jAo4pj/images/748134798-06%20binarios%20e%20fints%20na%20pasta%20maven%20ja%20clicando%20com%20o%20direito%20e%20extraindo%20aqui%20.png)

Então a seguinte pasta irá surgir. 

![07 pasta ja extraida.png](https://bitbucket.org/repo/jAo4pj/images/3615953107-07%20pasta%20ja%20extraida.png)

Agora com os binários descompactados no local correto podemos prosseguir no tutorial,  boa leitura.

----

##configurando as variveis paths

Como já sabemos as variáveis **path** são variáveis do sistema que configuramos para facilitar o uso de ferramentas no nosso dia a dia, o **Maven** precisa ter suas **path's** configuradas de maneira adequada para proporcionar a nós mais produtividade.

Abra o painel de sistema windows + pause break

![08 pagina de sistema .png](https://bitbucket.org/repo/jAo4pj/images/1936793206-08%20pagina%20de%20sistema%20.png)
click em configurações avancadas

Click em Configurações avançadas do sistema.

![08.1 click em configurações avançadas do sistema .png](https://bitbucket.org/repo/jAo4pj/images/2233504765-08.1%20click%20em%20configura%C3%A7%C3%B5es%20avan%C3%A7adas%20do%20sistema%20.png)

Então irá abrir a aba de propriedades do sistema.

![10 tela de propriedades do sistema .png](https://bitbucket.org/repo/jAo4pj/images/2868333972-10%20tela%20de%20propriedades%20do%20sistema%20.png)

Click em variáveis de ambiente. 

![11.1 click em variaveis de ambiente .png](https://bitbucket.org/repo/jAo4pj/images/290185353-11.1%20click%20em%20variaveis%20de%20ambiente%20.png)

Então irá abrir a tela de variáveis de ambiente.

![11.2 tela de variaveis de ambiente .png](https://bitbucket.org/repo/jAo4pj/images/1543712924-11.2%20tela%20de%20variaveis%20de%20ambiente%20.png)

Click em ***Novo***

![11.3 tela de variaveis click em novo.png](https://bitbucket.org/repo/jAo4pj/images/2788938709-11.3%20tela%20de%20variaveis%20click%20em%20novo.png)

Então abrirá a tela para ser criada uma nova variável **path**.

![12 tela para criar uma nova path.png](https://bitbucket.org/repo/jAo4pj/images/4038079063-12%20tela%20para%20criar%20uma%20nova%20path.png)

Então nos campos **Nome da variável** e **Valor da variável** escreve respectivamente **M2_HOME** e **caminho da pasta do Maven** (obs: o caminho deve estar um nível a cima da pasta *bin* para que englobe a pasta *bin* e todas as outras pastas que estão dentro da pasta  descompactada dentro da pasta *Maven*).

![12.3 crie a variavel m2 home .png](https://bitbucket.org/repo/jAo4pj/images/567282156-12.3%20crie%20a%20variavel%20m2%20home%20.png)

Click em Ok.

![12.3.1 crie a variavel ok.png](https://bitbucket.org/repo/jAo4pj/images/1080995627-12.3.1%20crie%20a%20variavel%20ok.png)

Agora Ache a variável **path** e a selecione.

![14 select variavel path.png](https://bitbucket.org/repo/jAo4pj/images/3737387661-14%20select%20variavel%20path.png)

Click em editar
 
![14.4 editar.png](https://bitbucket.org/repo/jAo4pj/images/1348934657-14.4%20editar.png)

No campo **valor da variável** adicione após o ultimo **;** o caminho por extenso da pasta com os descompactados do **Maven** não esqueça de adicionar o ***\bin*** e fechar tudo com **;**.

![15 variavel maven com barra binaria .png](https://bitbucket.org/repo/jAo4pj/images/2327899051-15%20variavel%20maven%20com%20barra%20binaria%20.png)

Click em OK

![15.12 click em ok.png](https://bitbucket.org/repo/jAo4pj/images/729500880-15.12%20click%20em%20ok.png)

Agora Temos o **Maven** configurado instalado e funcionando, mas será que está mesmo funcionando? Borá testar !!!

----

##verificando as configurações

Click no menu iniciar e na barra de pesquisas digite CMD

![17 click no menu iniciar e na barra  de pesquisar digite cme.png](https://bitbucket.org/repo/jAo4pj/images/3101749870-17%20click%20no%20menu%20iniciar%20e%20na%20barra%20%20de%20pesquisar%20digite%20cme.png)

Click em no CMD então ira abrir o prompt de comandos do windows, então digite **mvn -version**.

![24 então digite mvn - version.png](https://bitbucket.org/repo/jAo4pj/images/645371283-24%20ent%C3%A3o%20digite%20mvn%20-%20version.png)

Tecle enter e devera aparecer a seguinte mensagem no console.

![25 finish.png](https://bitbucket.org/repo/jAo4pj/images/3819921466-25%20finish.png)

Caso a mensagem a cima tenha aparecido para você parabéns esta com tudo pronto para baixar nosso Framework. 


Parabéns por ter concluído nosso tutorial.

----


Dúvidas, sugestões ou criticas. [Entre em contato com os responsáveis pelos projetos Framework de automação BDT RSI e Wiki de treinamentos para o Framework BDT RSI](./Fale conosco).