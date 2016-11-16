****Welcome to the HBaseSparkDemo wiki!

### prerequisite

* HBase running 
* Maven

### Compile/Build Project

mvn clean compile package

### Creating the table users

java -cp ./target/SparkHbaseProject-0.0.1-SNAPSHOT-jar-with-dependencies.jar fr.finaxys.manager.UsersTableCreator

### Adding Users

java -cp ./target/SparkHbaseProject-0.0.1-SNAPSHOT-jar-with-dependencies.jar fr.finaxys.client.UsersTool **add** rowKey userName mail passwd 

_Exemple_

java -cp ./target/SparkHbaseProject-0.0.1-SNAPSHOT-jar-with-dependencies.jar fr.finaxys.client.UsersTool add 111 "Mark" mark@gmail.com abc123

### Listing Users

java -cp ./target/SparkHbaseProject-0.0.1-SNAPSHOT-jar-with-dependencies.jar fr.finaxys.client.UsersTool **list**

