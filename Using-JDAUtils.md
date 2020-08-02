## Using jdautils [![Stable Release](https://img.shields.io/github/v/release/jaimss/jdautils?color=brightgreen&label=stable)](https://github.com/Jaimss/jdautils/releases) [![Latest Release](https://img.shields.io/github/v/release/jaimss/jdautils?color=ffaa00&include_prereleases&label=latest)](https://github.com/Jaimss/jdautils/releases)
You can include jdautils in your project using either maven or gradle. Remember to replace `VERSION` below with the latest stable version from above!

The best way to include jdautils is via [jitpack](https://jitpack.io/#Jaimss/jdautils). To use jitpack, click the releases tab and then scroll down and select maven/gradle depending on what you are using.

If you prefer to not use jitpack, you can clone the repository, and install the library to your local maven repository.
- Run `git clone https://github.com/Jaimss/jdautils.git` or use GitHub Desktop. Whichever you prefer, just find a way to clone the repository.
- Checkout the latest stable release from above, or just download the code directly from there.
- Navigate into the root directory and run `./gradlew clean publishToMavenLocal`. This will install it in your local maven repository.
- Follow the guide below for gradle/maven depending on what you are using.

### Gradle
```gradle
repositories {
    mavenLocal()
}
dependencies {
    implementation 'dev.jaims:jdautils:VERSION'
}
```
### Maven
No repository is necessary since it is in your local repository.
```xml
<dependency>
    <groupId>dev.jaims</groupId>
    <artifactId>jdautils</artifactId>
    <version>VERSION</version>
</dependency>
```