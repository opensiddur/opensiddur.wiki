This page contains notes about the installation process for eXist XML db containing Open Siddur code

#Obtaining the source code

The Open Siddur source code is stored in a [repository on Github] (https://github.com/opensiddur/opensiddur). To obtain the source:
```console
$ git clone git://github.com/opensiddur/opensiddur.git
```
Non-committers are given read-only access to the repository. Commit access is granted to those who make code contributions to the project via the discussion list or through contact with the developers. To make local changes, you may fork the project. To push back features, set up a pull request.

Compiling the full source code assumes you have the following programming tools:
* Basic UNIX utilities that are usually in the binutils package (cp, rm, a shell)
* [rsync] (http://rsync.samba.org/) incremental file transfer application
* [git] (http://git-scm.com/) distributed revision control system. Version 1.7 or above is recommended.
* [Subversion] (http://subversion.tigris.org) source code management system (svn). Some of our dependencies use subversion. Version 1.6 is recommended. Version 1.7 causes known issues.
* [GNU make] (http://www.gnu.org/software/make/)
* A Java Development Kit [from Oracle] (http://www.oracle.com/technetwork/java/javase/downloads/index.html) or [OpenJDK] (http://openjdk.java.net), that supports Java 6, or above. Note that the eXist developers do not support OpenJDK (although OpenJDK 7 nearly supported). Most development on Open Siddur is done on OpenJDK 7.
* [ant] (http://ant.apache.org/) build tool for Java
* Installing a copy of the database using our installer requires [Python 2.6] (http://www.python.org) or higher.
* [expect] (http://www.nist.gov/el/msid/expect.cfm) automation tool
* [libxml2] (http://www.xmlsoft.org/downloads.html) (for xmllint and xsltproc); and a [Perl] (http://www.perl.org/) programming environment are expected to be on most development systems, or are easily downloadable. You will also need the [lxml Python library] (http://lxml.de/index.html#download).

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

We assume that you have downloaded our sources from our git repository. Unless otherwise noted, all commands should be run from the root of the source code branch in your working copy. All active development is taking place in the `master` branch.

If you have trouble, first check the Troubleshooting section below.

By default, the database will install to `/usr/local/opensiddur`.  To change the destination directory, edit Makefile.local and add a line:
```make
EXIST_INSTALL_DIR = <your choice of directory>
```
It is ''recommended'' that you change the default administrative password in Makefile.local, by adding the line:
```make
ADMINPASSWORD = <your choice of password>
```
Also, it is **required** to set the following:
```make
JAVA_HOME = <location of your JRE>
```
`JAVA_HOME` should point the location where bin/java is, after all symbolic links have been dereferenced, for example, on Debian Linux for x86-64, it could be `/usr/lib/jvm/java-7-openjdk-amd64`.

To begin the installation, use:
```console
$ make db-install
```

After installing the database, to install the Westminster Leningrad Codex Tanach into your database, use
```console
$ make db-install-wlc
```

#Testing and use

## Database startup
Once the installer is complete, the database can be started by running (assuming it's installed at /usr/local/opensiddur):
```console
$ /usr/local/opensiddur/bin/startup.sh
```

If you can go to:
* <http://localhost:8080/> and see a directory listing from eXist, eXist is installed correctly and running.
* <http://localhost:8080/code/apps/translit/translit.xql> and see a simple transliterator app, XSLTForms is working correctly.
* <http://localhost:8080/api> and see an HTML list with API functions, the API is working correctly.

You can run all pre-release API tests by running:
* <http://localhost:8080/code/queries/pre-release-testing.xql> 

Failed tests should be reported on [opensiddur-tech](http://groups.google.com/group/opensiddur-tech/).

##Database shutdown

The database should always be shut down properly!

The database can be shut down by running:
```console
$ /usr/local/opensiddur/bin/shutdown.sh -p ''Your admin password'' -l xmldb:exist://localhost:8080/xmlrpc/db
```
The database should be shutdown properly using this command; otherwise, database corruption may result.

# Uninstalling

To remove the installed database, use:
```console
$ make db-uninstall
```

# Troubleshooting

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
$ rm -fr /usr/local/opensiddur
```
before re-running 
```console
$ make clean
$ make db-install
```
make clean will not uninstall an installed copy of the database.

##eXist build errors after a major upgrade

Try re-checking out eXist. Before running make db-install, run:
```console
$ rm -fr lib/exist
```

##Error creating directory

If you get "ERROR: Could not create directory /usr/local/opensiddur" you can create this directory using standard commands and give yourself permissions:
```console
 $ sudo mkdir /usr/local/opensiddur
 $ sudo chown $USER /usr/local/opensiddur
```