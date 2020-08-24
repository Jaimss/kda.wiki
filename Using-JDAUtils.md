## Using jdautils [![Stable Release](https://img.shields.io/github/v/release/jaimss/jdautils?color=brightgreen&label=stable)](https://github.com/Jaimss/jdautils/releases) [![Latest Release](https://img.shields.io/github/v/release/jaimss/jdautils?color=ffaa00&include_prereleases&label=latest)](https://github.com/Jaimss/jdautils/releases)
You can include jdautils in your project using either maven or gradle. Remember to replace `VERSION` below with the latest stable version from above!

### Gradle
###### For Releases (will be fine in most cases):
```gradle
repositories {
    maven { url 'https://repo.jaims.dev/repository/maven-releases/' }
}
```
###### For Snapshots (If you need to use experimental features for some reason):
```gradle
repositories {
    maven { url 'https://repo.jaims.dev/repository/maven-snapshots/' }
}
```
###### Finally, add the dependency.
```gradle
dependencies {
    implementation 'dev.jaims.jdautils:common:VERSION'
}
```
### Maven
###### For Releases (will be fine in most cases):
```xml
<repository>
  <id>jaims-releases</id>
  <url>https://repo.jaims.dev/repository/maven-releases/</url>
</repository>
```
###### For Snapshots(if you need to use experimental features):
```xml
<repository>
  <id>jaims-releases</id>
  <url>https://repo.jaims.dev/repository/maven-snapshots/</url>
</repository>
```
###### Finally, add the dependency:
```xml
<dependency>
    <groupId>dev.jaims.jdautils</groupId>
    <artifactId>common</artifactId>
    <version>VERSION</version>
</dependency>
```