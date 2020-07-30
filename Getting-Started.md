## Getting Binaries
Binaries and dependency information for Maven, Gradle and others can be found at https://bintray.com/p7s1qa/sevenfacette-jvm.

Example for Gradle:
### Gradle

```
repositories {
    maven {
        url "https://dl.bintray.com/p7s1qa/sevenfacette-jvm"
    }
    jcenter()
}

dependencies {
    implementation 'de.p7s1.qa.sevenfacette:core-jvm:0.5.2'
    implementation 'de.p7s1.qa.sevenfacette:web-jvm:0.5.2'
}
```
