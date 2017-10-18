## Introdução

  Iremos utilizar o archetype do Framework para construir nosso projeto, um archetype cria um protótipo de projeto a partir de um modelo escolhido.

## Pré requisitos
   
  Você precisará ter instalado e configurado em sua máquina, (alguns destes recursos não necessitam de uma instalação apenas se fazendo necessário seu download e configurações). 
 
 * [[ Java JDK 1.8 | Baixando, configurando e instalando  Java JDK 1.8 ]].
 * [[ GIT 2.14.1 | Baixando e  instalando GIT 2.14.1.]].
 * [Google Chrome](https://www.google.com.br/chrome/browser/desktop/index.html).
 * [[Apache Maven 3.5 | Baixando e configurando Apache Maven 3.5 ]].
 * [[ide | IDE ]].
 * [[Chrome Driver | Chrome Driver ]].

## Baixando o archetype para nosso repositório local

   Iremos começar clonando um repositório GIT em nossa máquina,
   (Obs: recomendamos que por motivos de boas praticas crie um diretório no caminho **C:\User\{seu.usuario}\Archetype**).

   Para continuar com a clonagem do repositório e download do archetype click [[aqui | Baixando o archetype para nosso repositório local]].
   
      
vai para o novo =   Use o comando "*git clone https://github.com/OpenBDT/archetype.git*"

## Instalação

   Após realizar o passo de clonagem e download do archetype com sucesso, iremos realizar a instalação do archetype, para instalar o archetype que você baixou clique [[aqui | instalação do Archetype]] e vá para o nosso tutorial de instalação do archetype. 


vai para o novo = execute os comandos "**cd pasta_repositorio_clonado_do_archetype**", dentro desta pasta execute o comando "**mvn clean install -DskipTests=true**".

vai para o novo = Isso ira instalar o archetype em seu catalogo local.

## Reutilização do archetype
   
   (Obs: Esta parte e opcional caso não queira vela pode pula-la).
   Para que você possa reutilizar o archetype em outras máquinas sem precisar baixá-lo novamente da web, exclua a pasta 
   "*target*" que foi gerada durante a instalação dentro da pasta do repositório clonado.
   (Obs: se você está seguindo nosso tutorial ate aqui provavelmente sua target estará dentro do caminho **C:\User\
   {seu.usuario}\Archetype\Archetype**)

## Criação do projeto via archetype

   Agora que configuramos todos os pré requisitos baixamos e instalamos corretamente o archetype iremos iniciar a geração 
   de nosso [[primeiro projeto com o archetype OpenBDT | gerando meu primeiro projeto com o archetype OpenBDT ]].
   
nova = Criaremos um maven project, abra o 
nova =   git bash no diretório que deseja criar o projeto e execute o comando "**mvn archetype:generate -
nova =   DarchetypeCatalog=local**" 

nova =   * Sera apresentado sua lista de catálogos escolha o *__io.openBDT__* para isso basta digitar o id que aparece na nova = frente de *__OpenBDT__* e teclar enter. 

nova =   * Em "**groupId**" colocaremos o id de nosso projeto, por exemplo *__br.com.meu.projeto__*, ele consiste em 
nova = "__*domínio + nome da empresa*__" 
 
nova =   * O "**ArtifactId**" é sera o nome de seu projeto. 

nova =   * Sua "**version**" consiste em qual versão seu código está exemplos  "1.0" , "1.2" , "1.8" etc.  

nova =   * "**Package**" deixaremos em branco apenas teclaremos enter.

nova =   * Confira todos os dados caso estejam corretos apenas tecle "**Y**" e enter. 

nova =   Com isso seu projeto esta gerado. 

## Importando o projeto no eclipse 

   Com sua ide descompactada e aberta na workspace indicada por nossos tutoriais vá para a pagina inicial do eclipse 
   aberto e inicie os passos abaixo.
  
   * Clique em "**file**".
   * Clique em "**import**".
   * Selecione "**maven**".
   * Clique em "**existem maven projects into workspace**".
   * Clique em browser e procure pelo projeto que foi criado então "**selecionar pom**".
   * Clique em "**ok**".
   * Espere até que o eclipse termine o carregamento e construção, após isto seu projeto esta pronto para uso.

## Como usar o Framework OpenBDT ?

  * [[Primeira Automação | Compreendendo e executando exemplo de automação]].
