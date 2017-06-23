Before to compile the source code, the following libraries must be added to your local maven repository.
These are the commands, you should replace your own path.

`mvn install:install-file -Dfile=/Users/asanchez/Trash/virtuoso_driver/rdf4j_provider/lib/virtjdbc4_2.jar -DgroupId=virtjdbc -DartifactId=virtjdbc -Dversion=4.2 -Dpackaging=jar`

`mvn install:install-file -Dfile=/Users/asanchez/Trash/virtuoso_driver/rdf4j_provider/virt_rdf4j.jar -DgroupId=virtjdbc -DartifactId=virt_rdf4j -Dversion=4.0 -Dpackaging=jar`
