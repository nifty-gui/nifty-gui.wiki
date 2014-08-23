Nifty is using Maven as the buildsystem and git + GitHub for source code management. The first step to build Nifty is to download, install and learn [Maven](http://maven.apache.org/) & [git](http://git-scm.com
/documentation).

[Set up git](https://help.github.com/articles/set-up-git).

##Download & Build Nifty with Maven

1. `git clone git@github.com:void256/nifty-gui.git`
2. `cd nifty-gui && mvn clean package`

Maven will download all necessary dependencies automatically from either the [Maven Central Repository](http://search.maven.org/) or the [Nifty Maven Repository](http://nifty-gui.sourceforge.net/nifty-maven-repo/).