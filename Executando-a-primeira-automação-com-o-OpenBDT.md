## Configurações inicias

 ### Thucydides.properties

  Você precisará realizar algumas configurações no arquivo "**Thucydides.properties**".
  
  * Precisaremos explicitar qual web browser iremos utilizar, utilizarei o Google Chrome, Portanto o drive passa a ser: 
  "**webdriver.driver=chrome**".

  * Explicitaremos agora o drive para interagir com o browser, o meu drive é o "__chromedriver__" pois 
  utilizo o browser Google Chrome: "**webdriver.chrome.driver=C:/Users/Public/navegadores/Chrome/chromedriver.exe**".

  ### Utilizando outro browser
   
   Veja que para utilizarmos outro browser mudaremos o nome do browser e seus respectivo drivier para saber mais sobre quais browser o frame da suporte consulte a documentação do kokokokokoko
     #webdriver.driver=firefox
     #webdriver.chrome.driver=C:/desenvolvimento/tools/geckodriver-v0.11.1-win64/geckodriver.exe

     serenity.outputDirectory=C:/report/bdd