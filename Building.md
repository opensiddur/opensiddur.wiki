This page contains notes about the installation process for eXist XML db containing Open Siddur code

#Obtaining the source code

The Open Siddur source code is stored in a [repository on Github] (https://github.com/opensiddur/opensiddur). To obtain the source:
```console
$ git clone git://github.com/opensiddur/opensiddur.git
```
Non-committers are given read-only access to the repository. Commit access is granted to those who make code contributions to the project via the discussion list or through contact with the developers. To make local changes, you may fork the project. To push back features, set up a pull request.

## Setting up your local clone

This repository is structured using git-flow. The master branch contains released code. The develop branch contains unreleased code, and features are developed inside feature/name branches. To set up your local repository, install the git-flow plugin, then, after cloning the repository run

```console
$ git flow init
No branches exist yet. Base branches must be created now.
Branch name for production releases: [master] 
Branch name for "next release" development: [develop] 

How to name your supporting branch prefixes?
Feature branches? [feature/] 
Release branches? [release/] 
Hotfix branches? [hotfix/] 
Support branches? [support/] 
Version tag prefix? [] server-v
```

## Toolchain requirements

Compiling the full source code assumes you have the following programming tools:
* Basic UNIX utilities that are usually in the binutils package (cp, rm, a shell)
* [git] (http://git-scm.com/) distributed revision control system. Version 1.8 or above is required.
* A Java Development Kit [from Oracle] (http://www.oracle.com/technetwork/java/javase/downloads/index.html) or [OpenJDK] (http://openjdk.java.net), that supports Java 6, or above. OpenJDK 7 is recommended, and most development on Open Siddur is done on OpenJDK 7.
* [ant] (http://ant.apache.org/) build tool for Java
* [curl] (http://curl.haxx.se/) command line HTTP client
* [libxml2] (http://www.xmlsoft.org/downloads.html) (for xmllint and xsltproc); and a [Perl] (http://www.perl.org/) programming environment are expected to be on most development systems, or are easily downloadable. 

Under most (all?) GNU/Linux distributions, the required utilities that we don't ship are installable as packages from the standard software repositories.

Under Apple Mac OS X, the [XCode development kit] (http://developer.apple.com/tools/xcode/) includes the required utilities. XCode 4 and above includes git.

Under Microsoft Windows, you can get a Unix-like development environment from [Cygwin] (http://www.cygwin.com/). Note that the build process is not yet working on Cygwin. Unless you want to struggle (and if you do, tell us how you did it!), a real Unix or Linux environment (even a Linux VM) is much preferred.

##Additional setup

**Symbolic link** (do not copy) the following files to somewhere in the path (note: all paths are relative to the source code root).  These files must be in the same directory as their jar.
* lib/jing
* lib/trang
* lib/saxon
* lib/absolutize
* lib/tei/Roma/roma2.sh (to roma2)

For example, assuming your OpenSiddur code is in the directory `$SRC` and the path directory is `/usr/local/bin`: 
```console
$ ln -s $SRC/lib/trang /usr/local/bin/trang
```
You may need to have root access (or use `sudo` to gain root access) to write to `/usr/local`.

On single-user desktop installations, `/usr/local` can be made writable to the primary user. If you cannot use `/usr/local`, then use a bin directory in your home.

## Workaround for missing LaTeX
You can find out if you have a LaTeX installation that includes XeLaTeX by:
```console
$ which xelatex
```

If nothing is returned, then symbolic link $src/lib/fake-xelatex:
```console
$ ln -s $SRC/lib/fake-xelatex /usr/local/bin/xelatex
```

#Installation

We assume that you have downloaded our sources from our git repository. Unless otherwise noted, all commands should be run from the root of the source code branch in your working copy. All active development is taking place in the `develop` branch. The last released copy is included in the `master` branch.

If you have trouble, first check the Troubleshooting section below.

Make a copy of `build.properties` and call it `local.build.properties`, then edit the file:
```console
installdir=/usr/local/opensiddur
max.memory=2048
cache.size=256
adminpassword=Password
```

The installation directory, maximum memory and cache size, and admin password can be set from here.
It is ''recommended'' that you change the default administrative password (adminpassword).

To begin the installation from scratch, use:
```console
$ ant autodeploy
```

Alternatively, to begin installation with restoration of a backup, use
```console
$ ant autodeploy-with-restore
```

This should install eXist into `installdir`, create xar-extension packages in the `dist/` directory, and set them up for autodeployment.

#XAR installation

(Note: this manual process will only be necessary until the automation of installation is complete.)

1. Run `$installdir/bin/startup.sh`. This will run the autodeployment scripts. When you see something that looks like:

```console
14 Dec 2013 21:01:55,656 [main] INFO  (JettyStart.java [run]:224) - ----------------------------------------------------- 
14 Dec 2013 21:01:55,657 [main] INFO  (JettyStart.java [run]:225) - Server has started on ports 8080 8443. Configured contexts: 
14 Dec 2013 21:01:55,657 [main] INFO  (JettyStart.java [run]:234) - '/exist' 
14 Dec 2013 21:01:55,657 [main] INFO  (JettyStart.java [run]:250) - '/exist/openid' 
14 Dec 2013 21:01:55,658 [main] INFO  (JettyStart.java [run]:266) - '/exist/oauth' 
14 Dec 2013 21:01:55,658 [main] INFO  (JettyStart.java [run]:272) - ----------------------------------------------------- 
```

2. Shut down the database, return to the command line where it was run and press ^C.
3. Run `ant fix-restxq` to work around a [bug in eXist] (http://exist.2174344.n4.nabble.com/restxq-trigger-not-firing-while-xar-installs-td4661396.html).
4. Installation is now complete. You may now restart the database and use the software as normal.

#Testing and use

## Database startup
Once the installer is complete, the database can be started by running (assuming it's installed at /usr/local/opensiddur):
```console
$ /usr/local/opensiddur/bin/startup.sh
```

If you can go to:
* <http://localhost:8080/> and see a directory listing from eXist, eXist is installed correctly and running.
* <http://localhost:8080/exist/apps/opensiddur-demos/translit/index.html> and see a simple transliterator app, XSLTForms is working correctly.
* <http://localhost:8080/exist/restxq/api> and see an HTML list with API functions, the API is working correctly.

You can run all pre-release API tests by running:
* <http://localhost:8080/exist/apps/opensiddur-tests/index.html> 

Failed tests should be reported on [opensiddur-tech](http://groups.google.com/group/opensiddur-tech/).

##Database shutdown

The database should always be shut down properly!

The database can be shut down by running:
```console
$ /usr/local/opensiddur/bin/shutdown.sh -p ''Your admin password'' -l xmldb:exist://localhost:8080/exist/xmlrpc/db
```
The database should be shutdown properly using this command; otherwise, database corruption may result.

# Uninstalling

To remove the installed database and all the data contained in it, use:
```console
$ ant uninstall
```

# Troubleshooting

## Build hangs at git submodule update 

See issue #136 

##Stack space
If your server runs out of stack space (you get errors while trying to compile), edit /usr/local/opensiddur/bin/functions.d/eXist-settings.sh and change
```make
 JAVA_OPTIONS="-Xms128m -Xmx512m -Dfile.encoding=UTF-8";
```
to:
```make
 JAVA_OPTIONS="-Xms128m -Xmx512m -Xss64m -Dfile.encoding=UTF-8";
```
in the set_java_options() function (around line 83 in r768).

If you're running out of memory, try -Xmx1024m

After changing any of these settings, restart your server.

##Unexplained errors during run in the web browser
Turn off any Safari Extensions or Greasemonkey scripts that might be injecting code into the app's web pages.

##Reinstalling
In order to do a clean reinstall, you have to remove the entire installation of the database. If you installed your database to /usr/local/opensiddur, use
```console
$ ant uninstall
$ ant exist-clean
$ ant clean
```

##eXist build errors after a major upgrade

Try re-checking out eXist. Before running the ant install tasks, run:
```console
$ rm -fr lib/exist
```

##Error creating directory

If you get "ERROR: Could not create directory /usr/local/opensiddur" you can create this directory using standard commands and give yourself permissions:
```console
 $ sudo mkdir /usr/local/opensiddur
 $ sudo chown $USER /usr/local/opensiddur
```