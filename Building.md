This page contains notes about the installation process for eXist XML db containing Open Siddur code

# Obtaining the source code

The Open Siddur source code is stored in a [repository on Github] (https://github.com/opensiddur/opensiddur). To obtain the source:
```console
$ git clone git://github.com/opensiddur/opensiddur.git
```
Non-committers are given read-only access to the repository. Commit access is granted to those who make code contributions to the project via the discussion list or through contact with the developers. To make local changes, you may fork the project. To push back features, set up a pull request.

## Setting up your local clone

This repository is structured using git-flow. The `master` branch contains production released code. The `develop` branch contains pre-production released code, and features are developed inside `feature/name` branches. To set up your local repository, install the `git-flow` plugin, then, after cloning the repository run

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
* [git](http://git-scm.com/) distributed revision control system. Version 1.8 or above is required.
* A Java Development Kit [from Oracle] (http://www.oracle.com/technetwork/java/javase/downloads/index.html) or [OpenJDK](http://openjdk.java.net), that supports Java 8. Most development on Open Siddur is done on OpenJDK 8.
* [ant](http://ant.apache.org/) build tool
* [Maven](http://maven.apache.org) build tool
* [curl](http://curl.haxx.se/) command line HTTP client
* [libxml2](http://www.xmlsoft.org/downloads.html) (for xmllint and xsltproc); and a [Perl] (http://www.perl.org/) programming environment are expected to be on most development systems, or are easily downloadable.
* [docker](http://docker.com) to run tests locally from the build scripts.

Under most (all?) GNU/Linux distributions, the required utilities that we don't ship are installable as packages from the standard software repositories.

Under Apple Mac OS X, the [XCode development kit] (http://developer.apple.com/tools/xcode/) includes the required utilities. XCode 4 and above includes git.

Under Microsoft Windows, you can get a Unix-like development environment from [Cygwin] (http://www.cygwin.com/). Note that the build process is not yet working on Cygwin. Unless you want to struggle (and if you do, tell us how you did it!), a real Unix or Linux environment (even a Linux VM) is much preferred.

# Run from a docker image

The easiest way to get a local testing environment is to build a Docker image using `ant docker-run`. You can stop the container with `ant docker-stop`. All unit tests may be run from the Docker image with `ant test`.

The running Docker image (by default) will allow a connection on port 5000.

# Local installation

We assume that you have downloaded our sources from our git repository. Unless otherwise noted, all commands should be run from the root of the source code branch in your working copy. All active development is taking place in the `develop` branch. The last released copy is included in the `master` branch.

If you have trouble, first check the Troubleshooting section below.

The installation steps as performed by the CI/CD system (Travis CI) for installation on our own servers are in [this script](https://github.com/opensiddur/opensiddur/blob/develop/setup/gcloud-startup-script.sh). The `metadata` are user-supplied values:

* `BRANCH` is the branch to build (generally, `master` or `develop`)
* `PASSWORD` is the admin password of the database
* `EXIST_MEMORY` is the amount of memory to supply to the database. `3072` is a good value.
* `DYN_EMAIL`, `DYN_USERNAME`, `DYN_PASSWORD` are used for automatic updates of the DNS name service. This part can safely be ignored for local installations.
* `BACKUP_BUCKET_BASE` is the base name of a Google Cloud Storage bucket where backups will be stored. `-prod`, `-preprod` or `-feature` are appended, depending on the value of `BRANCH`. This can be ignored in a local installation
* `INSTALL_DIR` is the local installation directory.

The script will install everything we use on the Google Compute Engine server. Not all of the steps are necessary for a minimal local install.

If you can go to:
* <http://localhost:8080/> and see a directory listing from eXist, eXist is installed correctly and running.
* <http://localhost:8080/exist/apps/opensiddur-demos/translit/index.html> and see a simple transliterator app.
* <http://localhost:8080/exist/restxq/api> and see an HTML list with API functions, the API is working correctly.

## Database shutdown

The database should always be shut down properly!

The database can be shut down by running:
```console
$ /usr/local/opensiddur/bin/shutdown.sh -p ''Your admin password'' -l xmldb:exist://localhost:8080/exist/xmlrpc/db
```
The database should be shutdown properly using this command (or, for systems using systemctl, use `systemctl stop eXist-db`); otherwise, database corruption may result.

# Uninstalling

To remove the installed database and all the data contained in it, use:
```console
$ ant uninstall
```

# Troubleshooting

## Build hangs at git submodule update 

See [issue #136](https://github.com/opensiddur/opensiddur/issues/136) 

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

## Unexplained errors during run in the web browser
Turn off any Safari Extensions or Greasemonkey scripts that might be injecting code into the app's web pages.

## Reinstalling
In order to do a clean reinstall, you have to remove the entire installation of the database. If you installed your database to /usr/local/opensiddur, use
```console
$ ant uninstall
$ ant exist-clean
$ ant clean
```

## eXist build errors after a major upgrade

Try re-checking out eXist. Before running the ant install tasks, run:
```console
$ rm -fr lib/exist
```

## Error creating directory

If you get "ERROR: Could not create directory /usr/local/opensiddur" you can create this directory using standard commands and give yourself permissions:
```console
 $ sudo mkdir /usr/local/opensiddur
 $ sudo chown $USER /usr/local/opensiddur
```