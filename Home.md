Welcome to the love wiki!

# Overview

Last updated
    2017-02-04 
Language
    C++ 
Access level
    Read 

    1 Branch 2 Tags 12 Forks 17 Watchers 

Megasource is a CMake-buildable collection of all LÖVE dependencies.

It currently only works on Windows, but will also work on OSX. It could certainly also work on Linux, but good package managers makes megasource less relevant there.
# Prerequisites

* Windows.
* [Visual Studio 2013 (Express)](https://www.visualstudio.com/en-us/products/visual-studio-express-vs.aspx) preferably for desktop.
* [DirextX SDK](http://www.microsoft.com/en-us/download/details.aspx?id=6812) required for SDL2. If you encounter Error Code S1023 you may need to [uninstall some packages](https://support.microsoft.com/en-us/help/2728613/-s1023-error-when-you-install-the-directx-sdk-june-2010) and reinstall them after installing the DirectX SDK.
* [CMake 2.8.12](http://www.cmake.org/) or greater.
* [NSIS](http://nsis.sourceforge.net/) if you want to build the LÖVE installer.

# Building

To build just the dependencies:

$ hg clone https://bitbucket.org/rude/megasource megasource
$ cd megasource
$ cmake -G "Visual Studio 12" -H. -Bbuild
$ cmake --build build --target megatest --config Release

... or you can of course open the solution file in Visual Studio and build from there instead of invoking cmake --build.

If you want to build LÖVE, clone LÖVE into the libs folder. Megasource will automatically look for it there. E.g.:

$ hg clone https://bitbucket.org/rude/megasource megasource
$ cd megasource
$ hg clone https://bitbucket.org/rude/love libs/love
$ cmake -G "Visual Studio 12" -H. -Bbuild
$ cmake --build build --target love/love --config Release

The binaries can be found in build/love/Release.

If you want to build the installer, replace the previous build command with:

$ cmake --build build --target PACKAGE --config Release

A zip with the binaries and the installer will appear in build.
