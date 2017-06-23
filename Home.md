This short tutorial assumes that 

1. You have cloned this repository and switched to the branch virtuoso-7.2.4.2 in a path like /Users/asanchez/Documents/workspace/rdf4j
2. You have imported the folder /Users/asanchez/Documents/workspace/rdf4j as Eclipse project
3. You know Maven, the software project management

Before to compile the source code, the following libraries must be added to your local Maven repository.
These are the commands (you should replace it by your own path)

`mvn install:install-file -Dfile=/Users/asanchez/Trash/virtuoso_driver/rdf4j_provider/lib/virtjdbc4_2.jar -DgroupId=virtjdbc -DartifactId=virtjdbc -Dversion=4.2 -Dpackaging=jar`

`mvn install:install-file -Dfile=/Users/asanchez/Trash/virtuoso_driver/rdf4j_provider/virt_rdf4j.jar -DgroupId=virtjdbc -DartifactId=virt_rdf4j -Dversion=4.0 -Dpackaging=jar`

The files to install with Maven can be downloaded from [virtjdbc4_2.jar](https://bitbucket.org/asanchez75/rdf4j/downloads/virtjdbc4_2.jar) and [virt_rdf4j.jar](https://bitbucket.org/asanchez75/rdf4j/downloads/virt_rdf4j.jar)

Next, go to the folder /Users/asanchez/Documents/workspace/rdf4j where you have cloned this repository and run this command

`mvn clean package`

The wars files will be located in

/Users/asanchez/Documents/workspace/rdf4j/core/http/server/target/rdf4j-server.war
/Users/asanchez/Documents/workspace/rdf4j/core/http/workbench/target/rdf4j-workbench.war


