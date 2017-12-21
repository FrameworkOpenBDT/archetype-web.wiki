## Thucydides.properties

 Você precisará realizar algumas configurações no arquivo "**Thucydides.properties**".

  ### Browser

  * Precisaremos explicitar qual web browser iremos utilizar, utilizarei o Google Chrome, Portanto o drive passa a ser: 
  "**webdriver.driver=chrome**".

  * Explicitaremos agora o drive para interagir com o browser, o meu drive é o "__chromedriver__" pois 
  utilizo o browser Google Chrome: "**webdriver.chrome.driver=C:/Users/Public/navegadores/Chrome/chromedriver.exe**".

  ### Utilizando outro browser
   
   Para utilizar outro browser modificaremos o "__webdriver.driver__" e o "__webdriver.chrome.driver__", como no exemplo abaixo: 
       
       webdriver.driver=firefox
       webdriver.firefox.driver=C:/desenvolvimento/tools/geckodriver-v0.11.1-win64/geckodriver.exe

   Para consultar demais browser click aqui.

  ### Caminho Do Report
   
   O serenity produz report's e esse report's podem ser salvos no caminho mais comodo para você.
   
   Para salvar o report produzido pelo serenity  no caminho que deseja modifique a linha "**serenity.outputDirectory=C:/report/bdd**", apenas se faz necessário que modifique o caminho da pasta e o Framework estará pronto para salvar seus report's no diretório desejado.
   
## Projeto.properties

você precisará realizar algumas configurações no arquivo "**Projeto.properties**".

   O Framework OpenBDT Produz Report para suas execuções, utilizando um de seus módulos.

   Os report's produzidos pelo Framework OpenBDT são gerados em uma pasta dentro do projeto que fica no caminho '**src\test\resources\template\production**', neste  local temos o report gerado pelo OpenBDT um arquivo index.html possui gráficos e dados de suas execuções para que assim você tenha uma noção visualmente clara de seus erros, falhas, pendencias e sucessos. 

  Caso tenha interesse em modificar o caminho da geração dos relatórios do Framework vá ate o arquivo '**Projeto.properties**' que se encontra na raiz de seu projeto e modifique a linha '**report.outputDirectory**' indicando nela um novo diretório.

## Gherkin

 O gherkin e o que usaremos para descrever os passos do nosso caso de teste, utilizando palavras como given, when, then e and nós iremos descrever o comportamento para o nosso caso de teste ou no caso do gherkin nosso cenário de teste veja abaixo o exemplo de gherkin que vem com seu primeiro projeto: 

`        feature: Cadastrar um usuário no site Automation Practice

         @usrum
         Scenario Outline: Cadastrar usuario um
          Given estou na pagina inicial do site "<url>"
          When clico em 'Sign in'
          And sistema apresenta tela de cadastro
          And preencho 'Email address' "<email_address>"
          And clico no botão 'Create an account'
          And sistema apresenta tela 'YOUR PERSONAL INFORMATION'
          And preencho radio-button 'Title' "<title>"
          And preencho 'First name*' "<first_name>"
          And preencho 'Last name*' "<last_name>"
          ....
          ....
          ....
          ....           
          Examples:
          | url                                     | email_address      | title | first_name | last_name |
          | http://automationpractice.com/index.php | teste@teste.com.br | mr.   | Teste      | Teste     |
`

(OBS: não colocamos todas as linhas que vem no exemplo do archetype pois seriam muitas linhas amais do que as que precisamos para ilustrar o conceito que queremos passar).
  
Veja acima que existem linhas com colunas separadas por "|' abaixo de "examples", estas linhas são o cabeçalho e linha de massa de nossa automação com esta estrutura a massa pode ter varias linhas com valores diferentes para cada linha possibilitando assim a execução de vários e vários casos de teste apenas modificando a massa sem que se precisem reescrever os cenários de test.

## Executando sua primeira automação
 
### JUnit

 Para executar o exemplo de automação abra a classe RunnerTest e executaremos a partir dela, clique com o botão direito dentro do arquivo da classe, depois clique em "run as" e por ultimo clique em "junittest".
 Obs: executando partindo do Junit você não irá obter os relatórios do Serenit e FrameworkOpenBDT.

### Maven 
 
