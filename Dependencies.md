All [Maven](https://mvnrepository.com/) dependencies shall be added to pom.xml file of your project: 

[Junit](https://mvnrepository.com/artifact/junit/junit) or [TestNG](https://mvnrepository.com/artifact/org.testng/testng/6.14.3)

[Selenium java](https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-java)

[ChromeDriver](https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-chrome-driver)

[EasyTest](https://mvnrepository.com/artifact/org.easetech/easytest-core)

[Selenium Support](https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-support/3.141.59) _for dropDown selection_


## Proprieties
```
    <properties>

        <maven.compiler.target>1.12</maven.compiler.target>
        <maven.compiler.source>1.12</maven.compiler.source>

    </properties>
```


## Dependencies
### **Pom.xml File**
```
<dependencies>
    <!-- https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-java -->
    <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-java</artifactId>
        <version>3.141.59</version>
    </dependency>

     <!-- https://mvnrepository.com/artifact/org.easetech/easytest-core -->
    <dependency>
        <groupId>org.easetech</groupId>
        <artifactId>easytest-core</artifactId>
        <version>1.4.0</version>
    </dependency>

    <!-- https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-chrome-driver -->
    <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-chrome-driver</artifactId>
        <version>3.141.59</version>
    </dependency>

    <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-api</artifactId>
        <version>3.141.59</version>
    </dependency>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>RELEASE</version>
        <scope>compile</scope>
    </dependency>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>RELEASE</version>
        <scope>compile</scope>
    </dependency>

    <!-- https://mvnrepository.com/artifact/org.testng/testng -->
    <dependency>
        <groupId>org.testng</groupId>
        <artifactId>testng</artifactId>
        <version>7.4.0</version>
        <scope>test</scope>
    </dependency>

    <!-- https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-support -->
    <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-support</artifactId>
        <version>3.141.59</version>
    </dependency>



</dependencies>
    <!-- It will avoid the Java: error: release version 5 not supported-->
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.0</version> <configuration>
                <release>12</release> </configuration>
            </plugin>
        </plugins>
    </build>
```

