## Importando o projeto no eclipse

## Introdução

   Iremos utilizar o arquétipo do Framework para construir nosso projeto em suma um arquétipo é um padrão ou modelo original a partir do qual todas as outras coisas do mesmo tipo são feitas.

## Baixando o arquétipo

   Iremos começar clonando um repositório GIT em nossa máquina.

   (Obs: recomendamos que crie no caminho **C:\User\My.USER\Archetype**).

   Use o comando **git clone https://github.com/OpenBDT/archetype.git**  

## Instalação

   Para a instalação do archetype execute os comandos "**cd + pasta_criada_no_clone_do_archetype**" e dentro desta pasta execute o comando "**mvn clean install -DskipTests=true**".

   Isso ira instalar o archetype em seu catalogo local.

## Reutilização do archetype
   
   Para que você possa reutilizar o archetype em outras máquinas sem precisar baixá-lo novamente da web exclua a pasta target que foi gerada durante a instalação, ainda dentro do diretório que executou o comando de instalação execute o comando "**rm -vrf target**".


## Criação do projeto via Archetype

   Com o archetype instalado em nosso catalogo criaremos um maven project, abra o git bash no diretório que deseja criar o projeto e execute o comando "**mvn archetype:generate -DarchetypeCatalog=local**" 

   * Sera apresentado sua lista de catálogos escolha o *__io.openBDT__* para isso basta digitar o id que aparece na frente de *__OpenBDT__* e teclar enter. 

   * Em "**grupo id**" colocaremos o id de nosso projeto, por exemplo *__br.com.my.projeto__*, ele consiste em "__*domínio + nome da empresa*__" 
 
   * O artefato id é sera o nome de seu projeto. 

   * Sua "**version**" consiste em qual versão seu código está exemplos  "1.0" , "1.2" , "1.8" etc.  

   * "**Packge**" deixaremos em branco apenas teclaremos enter. .

   * Confira todos os dados caso estejam corretos apenas tecle "**Y**". 

   Com isso seu projeto esta finalizado. 

## Importando o projeto no eclipse 

   Na pagina inicial do clipse aberto.
  
   * Clique em "**file**".
   * Clique em "**import**".
   * Selecione "**maven**".
   * Clique em "**existem maven projects into workspace**".
   * Clique em browser e procure pelo projeto que foi criado então "**selecionar pom**".
   * Clique em "**ok**".
   * Espere até que o eclipse termine o carregamento e construção, após isto seu projeto esta pronto para uso.


