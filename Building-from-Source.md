# Building from Source

## Prerequisites
### Dependencies
__MineCordBot__ requires __Java JDK 8__, you will need a compatible JDK installed on your system.
#### Java JDK
For Macintosh and Windows users, we recommend using the official [Oracle JDK](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html#javasejdk).  
For Linux users, using the latest version of [OpenJDK](http://openjdk.java.net/install/) _should_ work. (Make sure you grab the package(s) marked for development.)

#### Git
This is somewhat important, because you will need a Bash compatible terminal, and git, to run BuildTools.

Windows users should be using [Git for Windows](https://git-for-windows.github.io/), but can use one of the graphical wrappers for BuildTools.  
Mac users can follow [these instructions here](https://www.spigotmc.org/wiki/buildtools/#mac).  
Linux users can [check here](https://www.spigotmc.org/wiki/buildtools/#linux), but should check with their documentation if their distribution is not listed.

#### BuildTools
MineCordBot also requires [BuildTools.jar](https://www.spigotmc.org/wiki/buildtools/) to be ran at least once, against the latest version, in order to build. Currently MineCordBot builds against the 1.12 branch. In your terminal (GitBash on Windows), navigate to the directory with BuildTools.jar and type: `java -jar BuildTools.jar --rev 1.12`

###### Note
See [Known Issues](https://github.com/CyR1en/Minecordbot-v2/wiki/Building-from-Source#Known_Issues) before running BuildTools or building MineCordBot.

## Building MineCordBot
To build MineCordBot, assuming you have all the prerequisites checked, simply clone (or download an archive of) the repository to your local drive. After that, you will need to run the build through the Gradle wrapper included.

1. Using GitBash (or your Terminal emulator), navigate to the directory you want to clone the repository to.
```bash
cd ~/parent/directory/for/the/clone/
git clone https://github.com/CyR1en/Minecordbot-v2.git
## Optionally, you can switch to another branch if we set one up (ie: development, hotfix, etc.)
# git checkout [Branch Name] 
```
2. Once you have cloned the repository, you can go ahead and run the Gradle wrapper to build MineCordBot.
    * Windows
      * Run `gradlew build` from the Windows Command Line, or...
      * In GitBash, execute `bash gradlew.sh build`
    * Linux and Mac
      * Run `gradlew.sh build`
        * You might need to call as `/bin/bash gradlew build`
        * If your distribution does not use bash as it's shell, try `/bin/sh gradlew build`
3. Grab the built "Shaded" jar (`./build/libs/MineCordBot-2.*.*-Shaded.jar`) and place it in your test server's *plugins* folder.
4. Refer to the [Installation Page](https://github.com/CyR1en/Minecordbot-v2/wiki/Installation) and test the build.
5. Report any bugs you see on the [Discord Server](https://discord.gg/BxESKQv)

## Known Issues
* Gradle will not grab all the files generated or pulled in by BuildTools when using the Linux Subsystem for Windows 10. We do not provide support for this issue, __*Please use GitBash.*__
* Fedora 25 has issues with Security Certificates that prevent a pain-free build process. Refer to [this issue](https://github.com/CyR1en/Minecordbot-v2/issues/14) for a basic work-around.

## Automated Scripts
There are two automated scripts available in the repository:
* *build.bat*
  * For use on Windows Exclusively
  * Non-interactive (Will run and close)
* *build.sh*
  * For use on Linux and Mac (Right-click and select to run in terminal)
  * Can be ran on Windows with GitBash (double-click)
  * Interactive (Provides warnings, and lets you read output before closing).

You may need to mark `build.sh` as an executable script, if you want to be able to double-click it from your file browser. The simplest way to do this is to use `chmod +x /path/to/build.sh` from a terminal. Some file browsers let you mark it as executable by right clicking the file and changing it's properties.