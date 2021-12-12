# Dependencies
## Tools
- [CMake](https://cmake.org/download/) _(At least v3.15)_  
- [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/) or [Visual Studio 2022 Build Tools](https://aka.ms/vs/17/release/vs_BuildTools.exe)
## Libraries
- [307lib](https://github.com/radj307/307lib)  
- [libunistd](https://github.com/robinrowe/libunistd)  

You can install the library dependencies from the commandline by using `git submodule init && git submodule update` from the repository root.

Once the directory is set up, you can use your preferred IDE if it supports building from CMakeLists.txt by opening it in the repository root directory & building, or manually by running `cmake .` & building using VS Build Tools.  

I haven't tested on other compilers, it is unlikely to work but may be possible with some minor changes.