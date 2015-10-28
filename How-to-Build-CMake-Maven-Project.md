### Building Version 2.8.11-b4 and Later

Since version 2.8.11-b4, cmake-maven-project will use OS activation to determine which profile to use. If you're building on a Linux system, it will automatically select the 'linux' profile; if you're running on a Windows system, it will automatically select the 'windows' profile.

OS profile activation can be overridden (if you have a Windows cross-compiling setup on a Linux machine, for instance). To select the Windows profile on a Linux machine, use:

    mvn -Pwindows,-linux install

This removes the 'linux' profile and adds the 'windows' one.

The following profiles are supported:

* windows
* linux
* mac

To clean an old build, run:

    mvn -P<profile> clean

### Building Version 2.8.11-b3 and Earlier

To build a version of cmake-maven-project, version 2.8.11-b3 and earlier, you need to supply the OS profile you want to use. It will not be auto-detected by the build system.  Instead you'll need to supply the OS profile at build time:

    mvn -P<profile> install

So, for example, to build on Linux:

    mvn -Plinux install

The following profiles are supported:

* windows
* linux
* mac

That's it!