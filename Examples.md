# Running The Nifty Examples

## A. From the Jars (File System or Command Line)

**Prerequisites:**

- [Download nifty-1.4.0-complete.zip](http://sourceforge.net/projects/nifty-gui/files/latest/download)
- [Extract](http://www.wikihow.com/Open-a-.Zip-File-Without-Winzip) nifty-1.4.0-complete.zip.
- Navigate to the extracted folder (assumed to be named ```nifty-1.4.0-complete```).

### LibGDX

**(Note: This jar is not yet included in the nifty-1.4.0-complete.zip download. See issue [#276](https://github.com/void256/nifty-gui/issues/276.).)**

- **File System:**
  - Double click ```nifty-examples-libgdx-desktop-1.4.1-SNAPSHOT-jar-with-dependencies.jar```

- **Command Line:**
  - ```java -jar nifty-examples-libgdx-desktop-1.4.1-SNAPSHOT-jar-with-dependencies.jar```

### Jogl

- **File System:**
  - Not yet possible

- **Command Line:**
  - Not yet possible

### Lwjgl

- **File System:**
  - Not yet possible

- **Command Line:**
  - Not yet possible

### Slick

- **File System:**
  - Not yet possible

- **Command Line:**
  - Not yet possible

## B. From Source (Command Line Only)

**Prerequisites:**

- **I.** Read [Working From Source](https://github.com/void256/nifty-gui/wiki/Working-from-Source).
- **II**. ```git clone https://github.com/void256/nifty-gui.git```
- **III**. ```cd nifty-gui```
- **IV**. ```mvn clean package```

### LibGDX

- **1.**```cd nifty-examples-libgdx```

- **2.**```java -jar desktop/target/nifty-examples-libgdx-desktop-1.4.1-SNAPSHOT-jar-with-dependencies.jar```

### Jogl

- **1.**```cd nifty-examples-jogl```

- **2.**```mvn exec:java -Dexec.mainClass=de.lessvoid.nifty.examples.jogl.all.AllDemoMain```

### Lwjgl

- **1.**```cd nifty-examples```

-

**Windows**

- **2.**```set MAVEN_OPTS="-Djava.library.path=target/natives"```

**OS X & Linux**

- **2.**```export MAVEN_OPTS="-Djava.library.path=target/natives"```

-

- **3.**```mvn exec:java -Dexec.mainClass=de.lessvoid.nifty.examples.all.AllExamplesMain```


### Slick

- **1.**```cd nifty-examples-slick2d```

-

**Windows**

- **2.**```set MAVEN_OPTS="-Djava.library.path=target/natives"```

**OS X & Linux**

- **2.**```export MAVEN_OPTS="-Djava.library.path=target/natives"```

-

- **3.**```mvn exec:java -Dexec.mainClass=de.lessvoid.nifty.examples.slick2d.all.AllDemoMain```