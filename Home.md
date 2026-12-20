Welcome to the CraftCoreLIB wiki!
CraftCoreLIB is a Cross-Platform LIB built for developers with utils calss for registries, handling events, network creation and more coming soon!!

# Getting Started
Setting Up the lib on your own project:
in your `build.gradle` file add this:
```groovy
repositories {
   maven {
      name = 'LiukRast Maven'
      url = 'https://maven.liukrast.net/'

   }

}


dependencies {

 //For Common Setup
    implementation("net.tearpelato:craftcorelib-common-1.21.1:${craftcorelib_version}")

//NeoForge Setup
    implementation("net.tearpelato:craftcorelib-neoforge-1.21.1:${craftcorelib_version}")

//Fabric Setup
   modImplementation("net.tearpelato:craftcorelib-fabric-1.21.1:${craftcorelib_version}")

}

```

and in your `gradle.properties` file add this:
//1.2.0 is actually the latest version, check always if there's a new version with breaking changes on curseforge or modrinth or by going to the maven
`craftcorelib_version=1.2.0`


reload the gradle and you're able to use the lib!!