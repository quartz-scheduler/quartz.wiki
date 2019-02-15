:toc:

This document contains tips and notes for anyone who wants to contribute to Quartz project.

## How can I get started?

Thank you so much for wanting to help this project! You can help in many ways:

* Review our user forums and answer questions
* Browse our code and give feedback
* Download our releases and use it to give feedback
* Review our issues tracker and try to fix some bugs by submitting Pull Request (PR)

## How should I submit PR?

Just like any GitHub project, you can get started by make a fork of our repository in your account, fix some code, commit it to your own repository, and then raise a PR against our repository. You do not need any permission to do so!

## What is CLA?

CLA = Contributor Agreement License. Substantial contributions require a CLA, in this case, a [Contributor Agreement Document](https://confluence.terracotta.org/download/attachments/27918462/Terracotta%20Individual%20Contributor%20Agreement%20v4.docx) must be filled-out and sent to Terracotta (contributors@terracotta.org) – indicating that you assign the copyright of the work to the Quartz project. This document only needs to be filled out once per contributor - not once for each contribution.

For small fix, or "drive-by" contribution, you do not need CLA! The submissions such as the following would not require you to sign a CLA

    * Bug fixes that have an obvious simple fix and do not change intended feature functionality;
    * Adding logging messages or debugging output;
    * Changes to build files;
    * Additions and changes to test files;
    * Minor doc additions or improvements;
    * Spelling/grammar fixes; Correcting typos;
    * Cleaning up comments in the code; or
    * Changes to white space or formatting;

For more details, see http://www.quartz-scheduler.org/community/contribute.html

## What IDE should I use?

You can use any programmer/text editor that makes you productive. The Quartz project uses Maven build tool, and all the modern Java IDE's support Maven pretty well. However keep in mind that ultimately any code changes must be able to build successful by command line using `./mvnw` script.

## How/where to fix bugs?

You should fix code for bugs in the lowest current active development branch. For example, the current active branches are:

```
quartz-2.3.x
quartz-2.4.x
quartz-3.0.x
```

Then you should fix bug in `quartz-2.3.x` branch, then merge commits upstream to other two branches. Careful with your merges so not to override code new code! In general, you can try to use git merge by branch name. We tried to keep them in sync. But if not possible, you can try to use cherry-pick the commits to merge upstream.

## Why the `./mvnw` script will not work on quartz-2.3.x branch?

This branch requires JDK7 to compile. If you have not ran at least once with `./mvnw` wrapper script, then using JDK7 might result in a error when downloading Maven Wrapper. The error you might get would look like this:

```
ZEMIANs-iMac:quartz-2.3.x zemian$ ./mvnw -v
/Users/zemian/src/quartz/quartz-2.3.x
Downloading https://repo1.maven.org/maven2/org/apache/maven/apache-maven/3.6.0/apache-maven-3.6.0-bin.zip

Exception in thread "main" javax.net.ssl.SSLException: Received fatal alert: protocol_version
	at sun.security.ssl.Alerts.getSSLException(Alerts.java:208)
	at sun.security.ssl.Alerts.getSSLException(Alerts.java:154)
	at sun.security.ssl.SSLSocketImpl.recvAlert(SSLSocketImpl.java:1961)
	at sun.security.ssl.SSLSocketImpl.readRecord(SSLSocketImpl.java:1077)
	at sun.security.ssl.SSLSocketImpl.performInitialHandshake(SSLSocketImpl.java:1312)
	at sun.security.ssl.SSLSocketImpl.startHandshake(SSLSocketImpl.java:1339)
	at sun.security.ssl.SSLSocketImpl.startHandshake(SSLSocketImpl.java:1323)
	at sun.net.www.protocol.https.HttpsClient.afterConnect(HttpsClient.java:515)
	at sun.net.www.protocol.https.AbstractDelegateHttpsURLConnection.connect(AbstractDelegateHttpsURLConnection.java:185)
	at sun.net.www.protocol.http.HttpURLConnection.getInputStream(HttpURLConnection.java:1299)
	at sun.net.www.protocol.https.HttpsURLConnectionImpl.getInputStream(HttpsURLConnectionImpl.java:254)
	at org.apache.maven.wrapper.DefaultDownloader.downloadInternal(DefaultDownloader.java:73)
	at org.apache.maven.wrapper.DefaultDownloader.download(DefaultDownloader.java:60)
	at org.apache.maven.wrapper.Installer.createDist(Installer.java:64)
	at org.apache.maven.wrapper.WrapperExecutor.execute(WrapperExecutor.java:121)
	at org.apache.maven.wrapper.MavenWrapperMain.main(MavenWrapperMain.java:50)
```

The easiest solution to fix this is to use a newer JDK (8 or 11) to run once with `./mvnw -v`, and let it download the tool first. Then you can switch back to JDK7 to build your quartz.

## Why the `./mvnw` script will not work on quartz-2.2.x branch?

If you tried to build on `quartz-2.2.x` branch and get following error:

```
ZEMIANs-iMac:quartz-2.2.x zemian$ ./mvnw -version
/Users/zemian/src/quartz/quartz-2.2.x
Exception in thread "main" java.lang.UnsupportedClassVersionError: org/apache/maven/wrapper/MavenWrapperMain : Unsupported major.minor version 51.0
	at java.lang.ClassLoader.defineClass1(Native Method)
	at java.lang.ClassLoader.defineClassCond(ClassLoader.java:631)
	at java.lang.ClassLoader.defineClass(ClassLoader.java:615)
	at java.security.SecureClassLoader.defineClass(SecureClassLoader.java:141)
	at java.net.URLClassLoader.defineClass(URLClassLoader.java:283)
	at java.net.URLClassLoader.access$000(URLClassLoader.java:58)
	at java.net.URLClassLoader$1.run(URLClassLoader.java:197)
	at java.security.AccessController.doPrivileged(Native Method)
	at java.net.URLClassLoader.findClass(URLClassLoader.java:190)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:306)
	at sun.misc.Launcher$AppClassLoader.loadClass(Launcher.java:301)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:247)
```

The solution can be found in the readme file for that branch:

The quartz-2.2.x branch requires `apache-maven-3.2.5` and JDK6 to compile, but the `mvnw` can only be setup 
using JDK7 or higher. So either you have to download `apache-maven-3.2.5` and JDK6 manually, or use JDK7 
or higher to setup `mvnw` like this:

	mvn -N io.takari:maven:wrapper -Dmaven=3.2.5

After this, then you can use `mvnw` wrapper.