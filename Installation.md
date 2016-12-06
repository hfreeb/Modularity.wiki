Installation
=========

Maven
----------------
Currently Modularity does not have a maven repo, making the installation process a little more complicated.

Firstly, in order to install Modularity, you must download the latest verison's jar off of the [releases](https://github.com/Desetude/Modularity/releases) page. After that, you must maven install the jar by executing the following, swapping out [JAR-FILE] and [VERSION] to the jar file's location and the jar's version respectively:
```bash
mvn install:install-file -Dfile=[JAR-FILE] -DgroupId=com.harryfreeborough -DartifactId=modularity -Dpackaging=jar -Dversion=[VERSION]
```

Once this has been done, in your maven project's pom.xml you must add Modularity as a dependency with the following:
```xml
<dependencies>
        <dependency>
            <groupId>com.harryfreeborough</groupId>
            <artifactId>modularity</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
    </dependencies>
```

Finally, you must shade Modularity with your project with the following:
```xml
 <build>
    <plugins>
        <plugin>
            <version>2.4.3</version>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals>
                        <goal>shade</goal>
                    </goals>
                    <configuration>
                        <artifactSet>
                            <includes>
                                <include>com.harryfreeborough:modularity</include>
                            </includes>
                        </artifactSet>
                    </configuration>
                 </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```
