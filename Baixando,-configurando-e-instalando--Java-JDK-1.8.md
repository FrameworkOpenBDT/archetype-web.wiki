[![seta 2 element.jpg](https://bitbucket.org/repo/jAo4pj/images/1623246559-seta%202%20element.jpg)](./Framework BDT RSI Versão 2.1)

----

----


#Configurando ambiente de desenvolvimento java (JDK)

----

##Introdução

olá colaborador, você já deve ter ouvido falar de java alguma vez na sua vida, mas você sabe o quê é o java? 

Vamos responder está questão com uma rápida explicação, Java é uma linguagem de programação orientada a objetos que utiliza os conceitos de maquina virtual (JVM) e bytecode para gerar códigos 100% portáveis, dado sua robustez e segurança entre outros vários atributos java conquistou o mercado e atualmente é a linguagem mais utilizada em aplicações e sites, caso tenha enterre-se de saber mais sobre java click [__aqui__](./Maravilhoso mundo do java).

----

## INICIANDO AS CONFIGURAÇÕES ##

Agora já possuímos uma noção do que é Java, então vamos iniciar as configurações do nosso ambiente de trabalho.

###Download

Para ir direto a página de download do Kit Java clique neste link : 
[__java JDK download__](http://www.oracle.com/technetwork/pt/java/javase/downloads/index.html)

Estando na página de download que deverá ser parecida com a da imagem abaixo:

![imagem da pagina de dowload inicial .png](https://bitbucket.org/repo/jAo4pj/images/3145787257-imagem%20da%20pagina%20de%20dowload%20inicial%20.png)




Selecione o download do kit Java Platform (JDK) 8u111 / 8u112.

![selecionar aqui o download.png](https://bitbucket.org/repo/jAo4pj/images/790602846-selecionar%20aqui%20o%20download.png)




Então esta página ira carregar:

![pagina carregada numero 3.png](https://bitbucket.org/repo/jAo4pj/images/2272529399-pagina%20carregada%20numero%203.png)




Em  **Java SE Development Kit 8u144** você ira aceitar os termos da licença **Accept License Agreement**:

![aceito os termos da oracle software.png](https://bitbucket.org/repo/jAo4pj/images/1665162825-aceito%20os%20termos%20da%20oracle%20software.png)


Com os termos aceitos você deverá selecionar o quite correspondente a seu sistema operacional caso não tenha total certeza qual a arquitetura de seu Sistema Operacional clique [aqui](./Versão do meu SO Windows) e aprenda como saber a versão do seu windows.

*imagem de download de quite para windows 32 bits*

![windows version my 32 bits.png](https://bitbucket.org/repo/jAo4pj/images/2015965113-windows%20version%20my%2032%20bits.png)

----

###Instalação
 
1° Passo: localize o .exe do java que você baixou (provavelmente estará na pasta Downloads caso não esteja clique [aqui](./Encontrando meus arquivos baixados pelo navegador) e aprenda como visualizar os downloads feitos pelo seu navegar e os caminhos dos arquivos baixados).

![pasta de download.png](https://bitbucket.org/repo/jAo4pj/images/2088741752-pasta%20de%20download.png)




2° Passo: Recorte para a pasta de usuário público de seu computador (sugestão na pasta de usuário publico crie uma pasta chamada java e cole o .exe dentro desta pasta, isso ajuda na organização do seu ambiente de trabalho).

![exe dentro de uma pasta no usuario publico.png](https://bitbucket.org/repo/jAo4pj/images/4175344030-exe%20dentro%20de%20uma%20pasta%20no%20usuario%20publico.png)





3° Passo: Click com o botão direito do mouse sobre o .exe e o execute como administrador.

![executando como adm.png](https://bitbucket.org/repo/jAo4pj/images/3599960989-executando%20como%20adm.png)




4° Passo: Está e a pagina inicial do instalador JDK Click em next.

![pagina inicial do instalador  jdk.png](https://bitbucket.org/repo/jAo4pj/images/1178316531-pagina%20inicial%20do%20instalador%20%20jdk.png)




5° Passo: Estas são algumas features opcionais não iremos mexer em nenhuma delas pois queremos utilizar todos estes maravilhosos recursos, click em next.

![features clicar em next.png](https://bitbucket.org/repo/jAo4pj/images/4164395327-features%20clicar%20em%20next.png)
 



6° Passo: Nesta parte podemos alterar o local da instalação por padrão sempre colocaremos em C:\Program Files\Java\jre1.8.0_144 (geralmente não precisamos setar este caminho ele por padrão) click em próximo.

![caminho da instalacao nao alterar.png](https://bitbucket.org/repo/jAo4pj/images/1612732477-caminho%20da%20instalacao%20nao%20alterar.png)





7° Passo: Aguarde o carregamento, java pode levar uma relevante quantidade de tempo para ser instalado quando a instalação for finalizada com sucesso aparecera a seguinte tela :

![apenas click em closed.png](https://bitbucket.org/repo/jAo4pj/images/282685849-apenas%20click%20em%20closed.png)




Click em close.



Parabéns agora você tem o java instalado em sua máquina, porém as configurações ainda não se consumaram, continue seguindo nosso tutorial.

----

### Adicionando Java as variáveis de ambiente


Sempre escutamos falar que é essencial configurar as variáveis de ambiente para alguns programas mas, O que e variável de ambiente e para que serve as tais variáveis? 

De forma resumida, variável de ambiente nada mais é do que uma variável que geralmente contém informações sobre o sistema, como caminhos de diretórios específicos, caminhos para executáveis, caminhos para binários, preferências do utilizador etc. elas são muito usadas para optimizar nossas tarefas do dia-a-dia ao deixar bem mais acessíveis recursos que usamos com demasiada frequência. 

Ao termino desta configuração de variáveis " path " seremos capazes de chamar comandos Java de qualquer parte do nosso disco.

Vamos ao passo a passo.

1° Passo: Acione as teclas "windows+pause/break" e aba de "Painel do Sistema": 

![painel de sistema.png](https://bitbucket.org/repo/jAo4pj/images/2463720965-painel%20de%20sistema.png)





Caso não tenha conseguido abrir o "Painel de Sistema" com o "windows+pause/break" Você também pode abri-lo realizando os seguintes procedimentos: [procedimentos de abertura do painel de sistema](./Versão do meu SO Windows).




2° Passo: Clique em "configurações avançadas do sistema" .

![click em configuracoes avancadas .png](https://bitbucket.org/repo/jAo4pj/images/3731578462-click%20em%20configuracoes%20avancadas%20.png)



Abrira a janela de "propriedades do sistema".

![propriedades do sistema.png](https://bitbucket.org/repo/jAo4pj/images/3434837017-propriedades%20do%20sistema.png)





3° Passo: Click em "variáveis de ambiente".

![clique em variaveis de ambiente .png](https://bitbucket.org/repo/jAo4pj/images/964824286-clique%20em%20variaveis%20de%20ambiente%20.png)




Então se abria uma pequena janela para a configurações das variáveis.

![janela de vairaveis de ambientwe .png](https://bitbucket.org/repo/jAo4pj/images/2415303364-janela%20de%20vairaveis%20de%20ambientwe%20.png)




4° Passo: No grid "variáveis do sistema" iremos selecionar a variável path (obs: caso ainda não exista crie uma).

![no grid selecione a path.png](https://bitbucket.org/repo/jAo4pj/images/1288933758-no%20grid%20selecione%20a%20path.png)




Click em editar

![click em editar .png](https://bitbucket.org/repo/jAo4pj/images/3637778631-click%20em%20editar%20.png)




Então sera aberta a tela de edição

![editar variavel de ambiente janela menor .png](https://bitbucket.org/repo/jAo4pj/images/2602596898-editar%20variavel%20de%20ambiente%20janela%20menor%20.png)





5° Passo: No campo valor da variável navegue até o último ponto e vírgula e comece a escrever após ele.

![variavel campo .png](https://bitbucket.org/repo/jAo4pj/images/3616464911-variavel%20campo%20.png)




Escreva por extenso o caminho de instalação do seu Java com o "\bin" para que o sistema saiba reconhecer os binários do Java (obs: orientamos que vá ate a pasta "bin" do Java instalado em program files, copie o caminho da pasta como texto assim é reduzida a possibilidade de erro na orientação da sua path)

*alguns sistemas dependendo da configuração vão estar com o caminho escrito como "arquivos de programas" ao invés de "program files" *

![arquivos e programas ou program fieles.png](https://bitbucket.org/repo/jAo4pj/images/1534815402-arquivos%20e%20programas%20ou%20program%20fieles.png)


Click com o direito do mouse e copie o endereço como texto.

![copiar endereco como texto .png](https://bitbucket.org/repo/jAo4pj/images/1762731245-copiar%20endereco%20como%20texto%20.png)


Após setar o caminho encerre sua escrita com ";" assim o sistema sabe que sua "path" Java termina ali.

![termino da escrita.png](https://bitbucket.org/repo/jAo4pj/images/3323696142-termino%20da%20escrita.png)


6° Passo: Click em "OK" para salvar a configuração da sua "path".

![click em ok para salvar a edicao da path.png](https://bitbucket.org/repo/jAo4pj/images/2384597881-click%20em%20ok%20para%20salvar%20a%20edicao%20da%20path.png)




Click em "OK" para sair.


![sai com o ok.png](https://bitbucket.org/repo/jAo4pj/images/3822124660-sai%20com%20o%20ok.png)




Click em "OK" para sair.

![sai com o ok das propriedades do sistema .png](https://bitbucket.org/repo/jAo4pj/images/4152352950-sai%20com%20o%20ok%20das%20propriedades%20do%20sistema%20.png)




Click em "x" para fechar o "Panela de Sistema".

![saaindo clicando no botao x.png](https://bitbucket.org/repo/jAo4pj/images/310684636-saaindo%20clicando%20no%20botao%20x.png)



----

###Iniciando testes de configuração

Agora iniciar o primeiro de dois testes para verificarmos se nosso ambiente java está devidamente configurado.


1° Passo: Abra o menu iniciar :

![iniciar .png](https://bitbucket.org/repo/jAo4pj/images/1081309902-iniciar%20.png)



Na barra de pesquisa digite "CMD", 

![aberto menu iniciar .png](https://bitbucket.org/repo/jAo4pj/images/3583419256-aberto%20menu%20iniciar%20.png)



Click no "CMD". 

![digitado cmd.png](https://bitbucket.org/repo/jAo4pj/images/2379117194-digitado%20cmd.png)



Então ira abir o Prompt de comandos do Windows.

![promp.png](https://bitbucket.org/repo/jAo4pj/images/3997900325-promp.png)



2° Passo: Digite no CMD "java - version" a seguinte mensagem devera ser exibida , " java version '1.8.0_144' ":
   
![java - version.png](https://bitbucket.org/repo/jAo4pj/images/2236114892-java%20-%20version.png)
Com esta mensagem temos certeza de que configuramos corretamente o java e o segundo teste não se faz tão necessário, porém e recomendável que você o faça.
 



3° Passo: Para o segundo teste iremos abrir o bloco de notas e digitar o trecho de código abaixo. 


```
#!java

public class Teste{
       public static void main(String [] args){
          
            System.out.println("Hello World");
       }
}

```

Após digitar este código iremos salva-lo em nossa "área de trabalho" com o nome "Teste" e a extensão iremos alterar de ".txt" para ".java"

![salvando como .java na area de trabalho .png](https://bitbucket.org/repo/jAo4pj/images/3687181512-salvando%20como%20.java%20na%20area%20de%20trabalho%20.png)



4° Passo: Na área de trabalho segure o shift e click com o direito do mouse, depois click em "abrir nova janela de comando aqui".

![area de trabalho .png](https://bitbucket.org/repo/jAo4pj/images/67097185-area%20de%20trabalho%20.png)





5° Passo: Digite no "CMD" o comando "javac" seguido pelo "nome+extensão", seguindo nosso tutorial tudo digitado deverá ficar "javac Teste.java" tecle enter para executar o comando de compilação "javac".




![digitando para compilar .png](https://bitbucket.org/repo/jAo4pj/images/3660141584-digitando%20para%20compilar%20.png)




Notara que surgiu um arquivo com o mesmo nome do nosso arquivo Java porém com a extensão ".class" este e o compilado do Java , a java virtual machine ira ler e interpretar este arquivo como um programa de computador escrito em bytecode.


![teste .callss a.png](https://bitbucket.org/repo/jAo4pj/images/2148853535-teste%20.callss%20a.png)





Agora iremos executar nosso arquivo de teste, ainda no CMD digite "java nome_do_arquivo",  seguindo nosso tutorial o comando deve ficar assim "java Teste" tecle enter então deverá aparecer a mensagem "olá mundo".


![Hello World.png](https://bitbucket.org/repo/jAo4pj/images/3074800885-Hello%20World.png)


----

Parabéns colaborador você acaba de concluir nosso tutorial de configuração do ambiente Java de desenvolvimento, para saber mais sobre Java voltado para automação web click [aqui](./Maravilhoso mundo do java).

----

----


Dúvidas, sugestões ou criticas. [Entre em contato com os responsáveis pelos projetos Framework de automação BDT RSI e Wiki de treinamentos para o Framework BDT RSI](./Fale conosco).