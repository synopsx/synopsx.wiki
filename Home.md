**SynopsX** is a lightweith framework which goal is to easily publish and expose XML scholarly corpora. It’s a full XQuery web application built with the native XML database BaseX.

## Resources

- [Introduction](introduction)
- [SynopsX live (working examples)](/synopsx/synopsx/wiki/working-examples)
- [How it works](/synopsx/synopsx/wiki/How-it-works)
- [How to use](/synopsx/synopsx/wiki/How-to-use)
- [SynopsX Reference](/synopsx/synopsx/wiki/Synopsx-Reference)
- [Realase notes](/synopsx/synopsx/releases)

***

Jump to: [Prerequisits](#Prerequisits) – [Installing](#installing) – [Using](#using) - [Modifying](#modifying)

## Prerequisits

SynopsX requires **[BaseX > 8.0](http://basex.org/products/download/all-downloads/)**
Since BaseX 8.0, Java 7 is required. We recommend you to use Java 8.

Open a terminal to check the Java JDK version with the following command: 

```bash
java --version
```

#### To install the last JDK from Oracle

- To download the last JDK from the Oracle Page : http://www.objis.com/formation-java/tutoriel-java-installation-jdk.html. - Before downloading choose the appropriate version (system + processor: i.e. Mac OSX x64)
- Go to you Downloads directory and double-click on the installation file: i.e.: jdk-8u60-macosx-x64.dmg or jdk-8u60-macosx-x64.exe
- Complete installation
- Open a terminal to check the Java JDK version (`java --version`)

## Installing

#### BaseX Installation

- Install BaseX by downloading the latest ZIP Archive from <http://basex.org/products/download/all-downloads/>
- Unzip the Archive
- Run BaseX to check if it works properly

#### Saxon Installation

- download from (choose the zipped directory, on top of the page): <http://sourceforge.net/projects/saxon/files/>
- unzip the downloaded files
- put the content (the .jar files) inside `basex/lib`

#### SynopsX Installation

- clone or download the latest SynopsX version from <https://github.com/synopsx/synopsx/releases>
- if you download the zip version, unzip `synopsx-master.zip` and rename `synopsx-master` to `synopsx`
- move `synopsx` directory into `basex/webapp`
- delete the restxq.xq file into `basex/webapp`

## Using

SynopsX is directly available on localhost when you start BaseX in HTTP server.

To start BaseX in HTTP server
```bash
cd <path-to-basex>
sh ./bin/basexhttp # run basex in http server
```

In a browser, go to [localhost:8984/](localhost:8984/)

## Modifying

If you want to modify how SynopsX is implemented or extend SynopsX with new features, fix bugs, click the "Fork" button in the top-right corner of this page, and then clone your fork from the command line by replacing *username* with your GitHub username:

```bash
git clone git://github.com/username/synopsx.git
```

Then, make a pull request to include your contributions.