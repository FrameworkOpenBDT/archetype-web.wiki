## Configurações inicias

 ### Thucydides.properties

  #### Browser

  Você precisará realizar algumas configurações no arquivo "**Thucydides.properties**".
  
  * Precisaremos explicitar qual web browser iremos utilizar, utilizarei o Google Chrome, Portanto o drive passa a ser: 
  "**webdriver.driver=chrome**".

  * Explicitaremos agora o drive para interagir com o browser, o meu drive é o "__chromedriver__" pois 
  utilizo o browser Google Chrome: "**webdriver.chrome.driver=C:/Users/Public/navegadores/Chrome/chromedriver.exe**".

  ##### Utilizando outro browser
   
   Para utilizar outro browser modificaremos o "__webdriver.driver__" e o "__webdriver.chrome.driver__", como no exemplo abaixo: 
       
       webdriver.driver=firefox
       webdriver.chrome.driver=C:/desenvolvimento/tools/geckodriver-v0.11.1-win64/geckodriver.exe

     serenity.outputDirectory=C:/report/bdd