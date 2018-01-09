## Prerequisites
### Dependencies
__Minecordbot__ requires __Java JDK 8__, you will need a compatible JDK installed on your system.
#### Java JDK
For Macintosh and Windows users, we recommend using the official [Oracle JDK](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html#javasejdk).  
For Linux users, using the latest version of [OpenJDK 8](http://openjdk.java.net/install/) will work. Some distributions will have separate packages for the Development Kit (JDK) and the Runtime Environment (JRE). Make sure you have the JDK by running `javac -version` from a terminal or TTY.

#### Git
This is somewhat important, because you will need a Bash compatible terminal, and git, to run BuildTools.

Windows users should be using [Git for Windows](https://git-for-windows.github.io/), but can use one of the graphical wrappers for BuildTools.  
Mac users can follow [these instructions here](https://www.spigotmc.org/wiki/buildtools/#mac).  
Linux users can [check here](https://www.spigotmc.org/wiki/buildtools/#linux), but should check with their documentation if their distribution is not listed.

#### BuildTools
> Since Minecordbot Version 2.2.0, BuildTools is no longer required. This section has been kept in the event you wish to build against a specific commit or archived release.

Minecordbot also requires [BuildTools.jar](https://www.spigotmc.org/wiki/buildtools/) to be ran at least once, against the latest version, in order to build. Currently Mineordot builds against the 1.12 branch. In your terminal (GitBash on Windows), navigate to the directory with BuildTools.jar and type: `java -jar BuildTools.jar --rev 1.12`

###### Note
See [Known Issues](https://github.com/CyR1en/Minecordbot/wiki/Building-from-Source#known-issues) before running BuildTools or building Minecordbot.

## Building Minecordbot
To build Minecordbot, assuming you have all the prerequisites checked, simply clone (or download an archive of) the repository to your local drive. After that, you will need to run the build through the Gradle wrapper included.

1. Using GitBash (or your Terminal emulator), navigate to the directory you want to clone the repository to.
```bash
cd ~/parent/directory/for/the/clone/
git clone https://github.com/CyR1en/Minecordbot.git
## Optionally, you can switch to another branch if we set one up (ie: development, hotfix, etc.)
# git checkout [Branch Name] 
```
2. Once you have cloned the repository, you can go ahead and run the Gradle wrapper to build Minecordbot.
    * Windows
      * Run `gradlew build` from the Windows Command Line, or...
      * In GitBash, execute `bash gradlew.sh build`
    * Linux and Mac
      * Run `gradlew.sh build`
        * You might need to call as `/bin/bash gradlew build`
        * If your distribution does not use bash as it's shell, try `/bin/sh gradlew build`
3. Grab the built "Shaded" jar (`./build/libs/Minecordbot-{version}-Shaded.jar`) and place it in your test server's *plugins* folder.
4. Refer to the [Installation Page](https://github.com/CyR1en/Minecordbot/wiki/Installation) and test the build.
5. Report any bugs you see on the [Issue Tracker](https://github.com/CyR1en/Minecordbot/issues/).

## Known Issues
* Gradle will not grab all the files generated or pulled in by BuildTools when using the Linux Subsystem for Windows 10. We do not provide support for this issue, __*Please use GitBash.*__

## Automated Scripts
There are two automated scripts available in the repository that wrap arround the *gradle.sh* - they are optional.
* *build.bat*
  * For use on Windows Exclusively
  * Non-interactive (Will run and close)
* *build.sh*
  * For use on Linux and Mac with a BASH-compatible shell.  
    * May need to be marked as an executable, depending on the system. (See the [chmod manpage](http://manpages.org/chmod).)
  * Can be ran on Windows through GitBash
  * Requires user intervention to exit when finished.
    * Allows reading the output if launched from a Graphical interface.