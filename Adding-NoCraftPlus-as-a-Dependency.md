Currently only maven is supported, Gradle will come shortly. Here is the maven import for your pom.xml file.

```xml
    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>com.github.VerduzcoTristan</groupId>
            <artifactId>NoCraftPlus</artifactId>
            <version>v2.0.5</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
```