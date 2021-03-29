## Getting Binaries
Binaries and dependency information for Maven, Gradle and others can be found at 
```
https://bintray.com/p7s1qa/sevenfacette-jvm.
```

Example for Gradle:
### Gradle

```
repositories {
    maven {
        url "https://dl.bintray.com/p7s1qa/sevenfacette-jvm"
    }
    jcenter() // 7Facette use binaries from the jcenter so you have to add this as repository. 
}

dependencies {
    implementation 'de.p7s1.qa.sevenfacette:core-jvm:1.0.2'
    implementation 'de.p7s1.qa.sevenfacette:web-jvm:1.0.2'
}
```
