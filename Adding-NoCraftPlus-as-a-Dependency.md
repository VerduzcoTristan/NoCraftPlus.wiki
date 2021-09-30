You can use Gradle or Maven to add NCP as a dependency. Here is the maven import for your pom.xml file.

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
            <version>v2.1.0</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
```

Here is the import for your build.gradle file
```gradle
	repositories {
		maven { url 'https://jitpack.io' }
	}
	dependencies {
	        implementation 'com.github.VerduzcoTristan:NoCraftPlus:v2.1.0'
	}
```