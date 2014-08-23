Nifty uses [git](http://git-scm.com/) + [GitHub](https://github.com/) for source code management and [Maven](http://maven.apache.org/) as the build system.

### Prerequisites
Please make sure you read & understand the following tutorials before continuing.

- [Installing Java Development Kit 6 (or Higher)](https://www3.ntu.edu.sg/home/ehchua/programming/howto/JDK_Howto.html)
- [Setting up git](https://help.github.com/articles/set-up-git)
- [Setting up Maven](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)
- [Creating a GitHub account](https://help.github.com/articles/signing-up-for-a-new-github-account)
- [Authenticating with GitHub from git](https://help.github.com/articles/set-up-git#next-steps-authenticating-with-github-from-git) 
- [Cloning a GitHub Repository: HTTPS vs SSH](https://help.github.com/articles/which-remote-url-should-i-use)
- [Forking a GitHub Repository](https://help.github.com/articles/fork-a-repo)
- [Interacting on GitHub](https://help.github.com/articles/be-social)
- [Submitting Pull Requests on GitHub](https://help.github.com/articles/using-pull-requests)

### Download

[HTTPS (Recommended)](https://help.github.com/articles/which-remote-url-should-i-use#cloning-with-https-recommended):

`git clone https://github.com/void256/nifty-gui.git`

[SSH](https://help.github.com/articles/which-remote-url-should-i-use#cloning-with-ssh):

`git clone git@github.com:void256/nifty-gui.git`

### Compile

1. `cd nifty-gui`
2. `mvn clean package`


Maven will download all necessary dependencies automatically from either the [Maven Central Repository](http://search.maven.org/) or the [Nifty Maven Repository](http://nifty-gui.sourceforge.net/nifty-maven-repo/) during the build process.