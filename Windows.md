## Introdução

  Iremos utilizar o archetype do Framework para construir nosso projeto, um archetype cria um protótipo de projeto a partir de um modelo escolhido.

## Pré requisitos
   
  Você precisará ter instalado e configurado em sua máquina, (alguns destes recursos não necessitam de uma instalação apenas se fazendo necessário seu download e configurações). 
 
 * [Java JDK 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) ou superior. 
 * [GIT 2.14.1](https://git-for-windows.github.io/) ou superior. 
 * [Google Chrome 61.03](https://www.google.com.br/chrome/browser/desktop/index.html) ou superior.
 * [Apache Maven 3.5](https://maven.apache.org/download.cgi) ou superior.
 * [Eclipse ide](https://www.eclipse.org/downloads/) 
 * [Chrome Driver](https://sites.google.com/a/chromium.org/chromedriver/downloads)

## Baixando o archetype

   Iremos começar clonando um repositório GIT em nossa máquina.

   (Obs: recomendamos que crie no caminho **C:\User\My.USER\Archetype**).

   Use o comando **git clone https://github.com/OpenBDT/archetype.git**  

## Instalação

   Para a instalação do archetype execute os comandos "**cd pasta_repositorio_clonado_do_archetype**", dentro desta pasta execute o comando "**mvn clean install -DskipTests=true**".

   Isso ira instalar o archetype em seu catalogo local.

## Reutilização do archetype
   
   Para que você possa reutilizar o archetype em outras máquinas sem precisar baixá-lo novamente da web exclua a pasta "*target*" que foi gerada durante a instalação, dentro do diretório que executou o comando de instalação execute o comando "**rm -vrf target**".

## Criação do projeto via archetype

   Com o archetype instalado em nosso catalogo criaremos um maven project, abra o git bash no diretório que deseja criar o projeto e execute o comando "**mvn archetype:generate -DarchetypeCatalog=local**" 

   * Sera apresentado sua lista de catálogos escolha o *__io.openBDT__* para isso basta digitar o id que aparece na frente de *__OpenBDT__* e teclar enter. 

   * Em "**groupId**" colocaremos o id de nosso projeto, por exemplo *__br.com.meu.projeto__*, ele consiste em "__*domínio + nome da empresa*__" 
 
   * O "**ArtifactId**" é sera o nome de seu projeto. 

   * Sua "**version**" consiste em qual versão seu código está exemplos  "1.0" , "1.2" , "1.8" etc.  

   * "**Package**" deixaremos em branco apenas teclaremos enter.

   * Confira todos os dados caso estejam corretos apenas tecle "**Y**" e enter. 

   Com isso seu projeto esta gerado. 

## Importando o projeto no eclipse 

   Na pagina inicial do eclipse.
  
   * Clique em "**file**".
   * Clique em "**import**".
   * Selecione "**maven**".
   * Clique em "**existem maven projects into workspace**".
   * Clique em browser e procure pelo projeto que foi criado então "**selecionar pom**".
   * Clique em "**ok**".
   * Espere até que o eclipse termine o carregamento e construção, após isto seu projeto esta pronto para uso.

## Como usar o Framework OpenBDT ?

  * [[Primeira Automação | Compreendendo e executando exemplo de automação]].
