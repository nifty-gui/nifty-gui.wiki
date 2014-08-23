= Introduction =

This explains what you need to download and get you up and running with Nifty GUI.

= What is Nifty and how does it work? =

This is now explained in detail in the [https://github.com/void256/nifty-gui/blob/1.4/nifty-core/manual/nifty-gui-the-manual-1.3.2.pdf Nifty manual].

= Using Nifty with Maven =

When your project is using Maven you can use the following dependencies:

'''Nifty Core:'''
```
<dependency>
  <groupId>lessvoid</groupId>
  <artifactId>nifty</artifactId>
  <version>1.3.3</version>
</dependency>
```

'''Nifty Default Controls'''
```
<dependency>
  <groupId>lessvoid</groupId>
  <artifactId>nifty-default-controls</artifactId>
  <version>1.3.3</version>
</dependency>
```

'''Nifty Style Black'''
```
<dependency>
  <groupId>lessvoid</groupId>
  <artifactId>nifty-style-black</artifactId>
  <version>1.3.3</version>
</dependency>
```

'''Nifty Lwjgl Renderer'''
```
<dependency>
  <groupId>lessvoid</groupId>
  <artifactId>nifty-lwjgl-renderer</artifactId>
  <version>1.3.3</version>
</dependency>
```

'''Nifty OpenAL/Lwjgl Soundsystem'''
```
<dependency>
  <groupId>lessvoid</groupId>
  <artifactId>nifty-openal-soundsystem</artifactId>
  <version>1.3.3</version>
</dependency>
```

'''Nifty Pauls Soundsystem'''
```
<dependency>
  <groupId>lessvoid</groupId>
  <artifactId>nifty-pauls-soundsystem</artifactId>
  <version>1.3.3</version>
</dependency>
```

'''Nifty Lwjgl/Slick Renderer'''
```
<dependency>
  <groupId>lessvoid</groupId>
  <artifactId>nifty-lwjgl-slick-renderer</artifactId>
  <version>1.3.3</version>
</dependency>
```

= Using Nifty Maven Repository =

Usually when you're using Maven and you need libaries that are not available in the Maven Central Repository you need to download and install the artifacts in your local repository to make it working. Well, but luckily you can use other remote repositories too! Like the Nifty Maven Repository hosted by sf.net as part of the Nifty Project. This means you can simply add this to your pom.xml and all of Niftys Artifacts are available to your project without the need to download them manually:

```
<repositories>
  <repository>
    <id>nifty-maven-repo.sourceforge.net</id>
    <url>http://nifty-gui.sourceforge.net/nifty-maven-repo</url>
  </repository>
</repositories>
```


= Build Nifty 1.3 without Maven from the downloadable jars =

The following steps explain downloading Nifty 1.3 Examples and build it with Eclipse:

I'm using Eclipse Helios but any other Version should do fine.

I've created a new Java project from the new project wizard.

I've downloaded the following jars from the Nifty sf.net project page:
* nifty-examples-1.3.3-sources.jar
* nifty-1.3.3.jar
* nifty-default-controls-1.3.3.jar
* nifty-lwjgl-renderer-1.3.3.jar
* nifty-style-black-1.3.3.jar
* nifty-openal-soundsystem-1.3.3.jar

I've extracted nifty-examples-1.3.3-sources.jar so that I have it's uncompressed content available.

I've copied the content of nifty-examples-1.3.3-sources to the src folder of the eclipse project. In fact I've just drag'n'droped everything to src.

I've created a libs folder in the project in eclipse and copied all the jars I've downloaded into this folder (besides the examples.jar of course).

The examples use lwjgl for rendering. So I've downloaded lwjgl 2.9.1 and copied "lwjgl.jar" and "lwjgl_util.jar" from the lwjgl distribution to the lib folder.

Nifty is using the XPP3 parser for XML parsing. So I've downloaded xpp3-1.1.4c.jar from [http://www.extreme.indiana.edu/dist/java-repository/xpp3/jars/] and added this as well to the libs folder (this specific version is simply the version nifty is using and I don't know what happens when one would use a different one ;-)

Now I've added all the jars to the java build path inside eclipse.

The project compiles now fine. I can run the AllExamplesMain project and only need to add -Djava.library.path=<path-to-lwjgl-natives-for-my-os> to get it running.


Here is a screenshot of the project:

[[/images/Nifty-Examples-1.2-Eclipse-Build-Example.png]]