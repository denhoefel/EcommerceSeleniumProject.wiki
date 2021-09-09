All [Maven](https://mvnrepository.com/) dependencies shall be added to pom.xml file of your project: 

[Junit](https://mvnrepository.com/artifact/junit/junit) or [TestNG](https://mvnrepository.com/artifact/org.testng/testng/6.14.3)

[Selenium java](https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-java)

[ChromeDriver](https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-chrome-driver)

[EasyTest](https://mvnrepository.com/artifact/org.easetech/easytest-core)


### **Pom.xml File**
```
    <!-- https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-java -->
    <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-java</artifactId>
        <version>3.141.59</version>
    </dependency>

    <!-- https://mvnrepository.com/artifact/junit/junit -->
    <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
        <version>4.13</version>
        <scope>test</scope>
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

