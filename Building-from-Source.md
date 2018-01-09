## Prerequisites
### Dependencies

#### Java JDK
Minecordbot requires __Java 8__, you will need a compatible Java Development Kit (JDK) installed on your system in order to build it.

Minecordbot officially supports Oracle's JDK, and we recommend this for most users running MacOS or Windows. The OpenJDK implementation tends to work just as well for BSD and Linux users. TravisCI is set to test against OpenJDK 8.

> **\*BSD / LINUX**: Distributions may package the JDK separate from the Java Runtime Environment (JRE).  
For example, *CentOS* and *Fedora* release the JDK as `java-1.8.0-openjdk-devel`. Check the [OpenJDK Installation Instructions](http://openjdk.java.net/install/) for specific distributions.

#### Git
> Optionally, you may grab an source archive from the releases page. Do note that git is a hard dependency for BuildTools, so it is still required for versions of MCB <= `v2.1.4`

Instructions for installing Git can be found on the official [documentation page](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git). \*BSD and Linux users can also check with their distribution's documentation. Windows users are limited to using [Git for Windows](http://gitforwindows.org/).

#### BuildTools
> Since Minecordbot Version 2.2.0, __BuildTools is no longer required__. This section has been kept in the event you wish to build against a specific commit or archived release.

Minecordbot, up until version 2.1.4, requires Spigot's [BuildTools](https://www.spigotmc.org/wiki/buildtools/) to be ran at least once, against the Spigot 1.12 (`--rev 1.12`.) Please see the documentation linked.

## Building Minecordbot
To build Minecordbot you will need to clone the repository, or download an archive from the releases page. After that, you will need to run the build through the included Gradle Wrapper.

1. Using your terminal (or GitBash), navigate to the directory you want to clone the repository. From here, you'll need to clone the repository as it shows on GitHub.
```bash
$ cd ~/parent/directory/for/the/clone/
$ git clone https://github.com/CyR1en/Minecordbot.git
```
2. Optionally, you can switch to another currently existing branch. (ie: development)
```bash
$ git checkout [Branch Name] 
```
2. Once you have cloned the repository, you can go ahead and run the Gradle Wrapper to build Minecordbot.
    * Windows
      * Run `gradlew build` from the Windows Command Line, or...
      * In GitBash, execute `bash gradlew.sh build`
    * Linux and Mac
      * Run `/bin/bash gradlew build`, or `./gradlew.sh build`
        * You can also try to run it under sh (/bin/sh)
        * You may need to mark gradlew.sh as an executable file - `chmod +x gradlew.sh` (See the [chmod manpage](http://manpages.org/chmod).)
3. Grab the freshly built "Shaded" jar (`./build/libs/Minecordbot-{version}-Shaded.jar`) and place it in your server's *plugins* folder. Feel free to rename it.
4. Refer to the [Installation Page](https://github.com/CyR1en/Minecordbot/wiki/Installation) and test the build.

Be sure to report any bugs during build or installation that you see to the [Issue Tracker](https://github.com/CyR1en/Minecordbot/issues/).

## Known Issues
* Gradle will not grab all the files generated or pulled in by BuildTools when using the Windows Linux Subsystem.

## Automated Scripts
There are two automated scripts available in the repository that wrap around the Gradle Wrapper - they are optional and only provided for your convenience.
* *build.bat*
  * For use on Windows Exclusively
  * Non-interactive (Will run and close)
* *build.sh*
  * For use on Linux and Mac with a BASH-compatible shell.  
    * May need to be marked as an executable, depending on the system.
    * Can be ran on Windows through GitBash
  * Requires user intervention to exit when finished.
    * Allows reading the output if launched from a Graphical interface.