Nifty is using Maven as the buildsystem and git + GitHub for source code management. The first step to build Nifty is to download, install and get used to [Maven](http://maven.apache.org/) and [git](http://git-scm.com/documentation).

##Download & Build Nifty with Maven

1. `git clone git@github.com:void256/nifty-gui.git`
2. `cd nifty-gui && mvn clean package`

Maven will now download all necessary libraries to compile Nifty automatically from the internet. The libs are either stored at the official Maven Repository or at the Nifty Maven Repository I just setup at sourceforge.net. You can visit the Nifty Maven Repo online to see what Library Versions are currently available [Nifty Maven Repo.](http://nifty-gui.sourceforge.net/nifty-maven-repo)

###Note:

This just builds the main nifty.jar. If you want to build other nifty-projects, for example the `nifty-default-controls` project which use nifty as one of their dependencies you should install nifty to your local maven repository with `mvn install`. This makes sure that the other projects find the latest version deployed.



This was easy, wasn't it!? XD