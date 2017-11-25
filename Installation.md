# Install etos into a local Eclipse IDE
At the moment, no update site is available to download etos directly from Eclipse IDE. Instead, you have to build your one. Fortunately, Maven make this step very common.

The paragraphes below describe how to build etos, then install it into an Eclipse IDE.

## Prerequisite
Maven 3 must be available in the system. It can be download from [maven.apache.org](https://maven.apache.org/download.cgi). Do not forget to add the `bin` folder to the `PATH` variable.

## Generate an update site
First, clone this repository:
```
git clone https://github.com/KazeJiyu/etos
```
Then execute the following command:
```
mvn install
```
An update site should have been generated in `releng/fr.kazejiyu.etos.pim.ecore.gen.scala.updatesite/target/repository`

## Install etos from the update site
From Eclipse IDE, go to `Help` > `Install New Software...`

Click `Add...` > `Local`.

Select `path/to/etos/releng/fr.kazejiyu.etos.pim.ecore.gen.scala.updatesite/target/repository`.

Check all available features, then click to `Finish`.

Restart Eclipse IDE ; etos should now be installed !
