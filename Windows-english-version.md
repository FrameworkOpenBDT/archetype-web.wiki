## Introduction

   We will use the Framework archetype to build our project in short an archetype is an original pattern or model from which all other things of the same type are made.

## Downloading the Archetype

   We will start cloning a GIT repository on our machine.

   (Note: We recommend that you create in the path ** C: \ User \ My.USER \ Archetype **).

   Use the ** git clone command https://github.com/OpenBDT/archetype.git**

## Installation

   For the installation of archetype execute the commands "** cd + folder_criada_no_clone_of_archetype **" and within this folder execute the command "** mvn clean install -DskipTests = true **".

   This will install the archetype in your local catalog.

## Reusing Archetype
   
   In order for you to reuse the archetype on other machines without having to download it again from the web, delete the target folder that was generated during the installation, even within the directory that executed the installation command execute the command "** rm -vrf target * * ".


## Creating the project via Archetype

   With the archetype installed in our catalog we will create a maven project, open the git bash in the directory that wants to create the project and execute the command "** mvn archetype: generate -DarchetypeCatalog = local **"

   * Your list of catalogs will be displayed choose the * __ io.openBDT __ * for this just enter the id that appears in front of * __ OpenBDT __ * and enter enter.

   * In "** group id **" we will put the id of our project, for example * __ br.com.my.project __ *, it consists of "__ * domain + company name * __"
 
   * The id artifact is the name of your project.

   * Your "** version **" is what version of your code examples are "1.0", "1.2", "1.8", and so on.

   * "** Packge **" will leave blank just press enter. .

   * Check all the data if they are correct just press "** Y **".

   With that your project is finished.

## Importing the project into eclipse

   On the front page of the clip open.
  
   * Click "** file **".
   * Click "** import **".
   * Select "** maven **".
   * Click "** there are maven projects into workspace **".
   * Click on browser and search for the design that was then created "** select pom **".
   * Click "** ok **".
   * Wait until the eclipse finishes loading and construction, after which your project is ready for use.