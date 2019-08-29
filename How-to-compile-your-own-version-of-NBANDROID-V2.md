`git clone https://github.com/NBANDROIDTEAM/NBANDROID-V2.git`
<br>
`cd ./NBANDROID-V2`
<br>
<br>
Now open the pom.xml file in the editor..
<br>
For example: `kate pom.xml`
<br>
In section:
```xml
       <profile>
            <id>Default-no-gradle</id>
            .
            .
            .
            <properties>
              .
              .
              .
                <nb.impl>incubator-netbeans-release-404-on-20190319</nb.impl>
                <version.nb>RELEASE100</version.nb>
            </properties>
        </profile>
```
Change the `nb.impl` to the implementation version of your Apache Netbeans.
<br>
You can find the version in About..
<br>
![About](https://user-images.githubusercontent.com/22594510/60372818-5054fa00-99fe-11e9-9bc3-97034a95a5b4.png)
<br>
Next, you need to change the version of the ANB libraries in the Maven repository `version.nb`
<br>
ANB 10.0 = RELEASE100, ANB 11.0 = RELEASE110, ANB 11.1 = RELEASE111
<br>
And we save the changes..
<br>
<br>
Java >= 10 is required for compilation, if you are using an older version as default then run:
<br>
`mvn -Dmaven.compiler.fork=true -Dmaven.compiler.executable=/path/to/javac clean install`
<br>
For Java >= 10 as default run: 
<br>
`mvn clean install`
<br>
And finally:
<br>
`mvn nbm:autoupdate`
<br>
`cd ./target/netbeans_site`
<br>
And here are your compiled modules...
