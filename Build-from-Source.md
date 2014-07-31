##Building Nifty from Source

Nifty is using Maven as the buildsystem and SVN for source code management. The first step to build Nifty is to download, install and get used to [Maven](http://maven.apache.org/) and [SVN](http://web.archive.org/web/20111021064052/http://subversion.tigris.org/).

###Get Source from SVN

You can find the whole Repository with all Nifty Projects here:

https://nifty-gui.svn.sourceforge.net/svnroot/nifty-gui

To build the main Nifty lib you'll only need to "svn co" the main "nifty" project but there are other interessting projects available.

#### Main Nifty Lib:
`svn co https://nifty-gui.svn.sourceforge.net/svnroot/nifty-gui/nifty/trunk nifty`

#### Nifty Examples:
`svn co https://nifty-gui.svn.sourceforge.net/svnroot/nifty-gui/nifty-examples/trunk/ nifty-examples`

#### Nifty Default Controls:
`svn co https://nifty-gui.svn.sourceforge.net/svnroot/nifty-gui/nifty-default-controls/trunk/ nifty-default-controls`

#### Nifty Style Black:
`svn co https://nifty-gui.svn.sourceforge.net/svnroot/nifty-gui/nifty-style-black/trunk/ nifty-style-black`

##Build Nifty with Maven

1. The first step would be to `svn checkout` Nifty:
`svn co https://nifty-gui.svn.sourceforge.net/svnroot/nifty-gui/nifty/trunk nifty` 
2. Next is to compile it and create the lib with Maven:
`cd nifty` `mvn clean package`
3. Well, that's it! :D You now should have a `nifty-<version>.jar` in the `nifty/target` directory.

Maven will now download all necessary libraries to compile Nifty automatically from the internet. The libs are either stored at the official Maven Repository or at the Nifty Maven Repository I just setup at sourceforge.net. You can visit the Nifty Maven Repo online to see what Library Versions are currently available [Nifty Maven Repo.](http://nifty-gui.sourceforge.net/nifty-maven-repo)

###Note:

This just builds the main nifty.jar. If you want to build other nifty-projects, for example the `nifty-default-controls` project which use nifty as one of their dependencies you should install nifty to your local maven repository with `mvn install`. This makes sure that the other projects find the latest version deployed.



This was easy, wasn't it!? XD