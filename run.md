# How to run/debug NBANDROID-V2 from NetBeans
This plugin depends on Gradle Support plugin. You need to install it to Netbeans.<br/>
1. Make copy of yours Netbeans 8.1 or 8.2 folder
2. Change `netbeans_default_userdir` and `netbeans_default_cachedir` to custom location in the file etc/netbeans.conf
```
netbeans_default_userdir="/custom/location/user_nb_android"
netbeans_default_cachedir="/custom/location/user_nb_android/var/cache"
```
3. Run the Copy of Netbeans and install Gradle Support plugin, at the time of writing this post version 1.4.4
4. Add new Profile to NBANDROID-V2 root project pom.xml
```
    <profiles>
        <profile>
            <id>your_name-NB82</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
            <build>
                <plugins>
                    <plugin>
                        <groupId>org.codehaus.mojo</groupId>
                        <artifactId>nbm-maven-plugin</artifactId>
                        <version>${version.nb.plugin}</version>
                        <extensions>true</extensions>
                        <configuration>
                            <netbeansInstallation>FULL_PATH_TO_NB_COPY</netbeansInstallation>
                            <netbeansUserdir>FULL_PATH_TO_CUSTOM_USER_DIR</netbeansUserdir>
                        </configuration>
                    </plugin>
                </plugins>
            </build>
            <properties>
                <version.nb>RELEASE100</version.nb>
                <asm.nb>asm-all-5.0.1</asm.nb>
                <nb.impl>yours_netbeans_build_implementation_version</nb.impl>
            </properties>
        </profile>
        ...
    <profiles>
```
5. Open project properties of the NBANDROID-V2 root project
6. Change Actions **Run project** and **Debug project** in your profile to:
* Run project<br/>
Execute goals: `nbm:cluster nbm:run-ide`
![](https://user-images.githubusercontent.com/22594510/52517225-65401500-2c38-11e9-83e2-3e22131d5977.png)
* Debug project<br/>
Execute goals: `nbm:cluster nbm:run-ide`<br/>
Set properties:<br/>
`jpda.listen=true`<br/>
`netbeans.run.params.debug=-J-Xdebug -J-Xrunjdwp:transport=dt_socket,suspend=n,server=n,address=${jpda.address}`<br/>
![](https://user-images.githubusercontent.com/22594510/52517260-23639e80-2c39-11e9-8d31-09a8451f98b1.png)
7. Select your profile and Run or Debug the NBANDROID-V2 plugin.