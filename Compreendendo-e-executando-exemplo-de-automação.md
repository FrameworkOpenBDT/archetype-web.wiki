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
       webdriver.chrome.driver=C:/desenvolvimento/tools/geckodriver-v0.11.1-win64/geckodriver.exe

   Para consultar demais browser click aqui.

  ### Caminho Do Report
   
   O Framework OpenBDT Produz Report para suas execuções, esses report's podem ser salvos no caminho mais comodo para você.
   Para salvar o report produzido no caminho que deseja modifique a linha "**serenity.outputDirectory=C:/report/bdd**", apenas se faz necessário que modifique o caminho da pasta e o Framework estará pronto para salvar seus report's no diretório desejado.


## Gherkin

 o gherking e o que usaremos para descrever os passos do nosso caso de teste, utilizando palavras como given, when, then e and nós iremos descrever o comportamento para o nosso caso de teste ou no caso do gherking nosso cenário de teste veja abaixo o exemplo de gherking que vem com seu primeiro projeto: 

`Feature: Cadastrar um usuario no site Automation Practice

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
  And preencho 'Email*' "<email>" da tela de cadastro
  And preencho 'Password*' "<password>"
  And seleciono dia 'Date of Birth' "<day_of_birth>"
  And seleciono mês 'Date of Birth' "<month_of_birth>"
  And seleciono ano 'Date of Birth' "<year_of_birth>"
  And preencho check-box 'Sign up for our newsletter!' "<check_box_newsletter>"
  And preencho check-box 'Receive special offers from our partners!' "<check_box_offers_from_partners>"
  And preencho 'Address*' "<address>"
  And preencho 'City*' "<city>"
  And seleciono'State*' "<state>"
  And preencho 'Zip/Postal Code*' "<zip_postal_code>"
  And seleciono'Country*' "<country>"
  And preencho 'Additional information*' "<additional_information>"
  And preencho 'Mobile phone*' "<mobile_phone>"
  And preencho 'Assign an address alias for future reference. *' "<address_alias>"
  And clico no botão 'Register >'
  Then sistema apresente tela 'MY ACCOUNT'

Examples:
| url                                     | email_address      | title | first_name | last_name | email               | 
| http://automationpractice.com/index.php | teste@teste.com.br | mr.   | Teste      | Teste     | teste9@teste.com.br | 
`

Veja acima que existem linhas com colunas separadas por | abaixo de examples, estas linhas são o cabeçalho e linha de massa de nossa automação com esta estrutura a massa pode ter varias linhas com valores deferentes para cada linha possibilitando assim a execução de vários e vários casos de teste apenas modificando a massa sem que se precisem reescrever os cenários de test.