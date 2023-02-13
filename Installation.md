• To import the library to your project, you have two options, can use a dependency manager such as **Maven** or **Gradle**, or can import the library jar to project BuildPath.

jars:
  - `XConfig-bukkit-1.1.6.jar` -> Contains the components for Bukkit platforms.
  - `XConfig-bungee-1.1.6.jar` -> Contains the components for BungeeCord platforms.

If you're using a Dependency Manager, must be insert the `repository` -> `https://jitpack.io/` and the `dependencies`.

Dependencies:
  - `com.github.InitSync.XConfig:bukkit:1.1.6` -> Import the adapt for `Bukkit` servers.
  - `com.github.InitSync.XConfig:bungee:1.1.6` -> Import the adapt for `BungeeCord` proxies.

Let's go to see some examples.

# Gradle Kotlin DSL
```Gradle
repositories {
  maven("https://jitpack.io/")
  mavenCentral()
}

dependencies {
  // Imports the 'Bukkit' adapt.
  implementation("com.github.InitSync.XConfig:bukkit:1.1.6")
}

tasks {
  shadowJar {
    relocate("net.xconfig.bukkit", "com.yourpackage.libs.xconfig")
    minimize()
  }
}
```

# Maven
```Xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io/</url>
  </repository>
</repositories>

<dependencies>
  <!-- Imports all the library components. -->
  <dependency>
    <groupId>com.github.InitSync.XConfig</groupId>
    <artifactId>bungee</artifactId>
    <version>1.1.6</version>
    <scope>compile</scope>
  </dependency>
</dependencies>

<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-shade-plugin</artifactId>
  <version>3.3.0</version>
  <executions>
    <execution>
      <phase>package</phase>
      <goals>
        <goal>shade</goal>
      </goals>
    </execution>
  </executions>
  <configuration>
    <relocations>
      <relocation>
        <pattern>net.xconfig.bungee</pattern>
        <!-- Relocates the library package into your project package. -->
        <shadedPattern>com.yourpackage.libs.xconfig</shadedPattern>
      </relocation>
    </relocations>
  </configuration>
</plugin>
```

• Made this the library must be appear you as an external library.