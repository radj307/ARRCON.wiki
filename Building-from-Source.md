# Dependencies
The project was made using VS2022 on x64 Windows.  
As of version 2.0.0, I am using CMake with the _Visual Studio 17 2022_ generator.  

### Windows
#### My libraries, use the `cmake` branch.
- [SharedLib](https://github.com/radj307/SharedLib)  
  Contains my string library & variadic/concept template helpers.
- [cli-opt-lib](https://github.com/radj307/cli-opt-lib)  
  Used for parsing commandline options
- [cpp-file-parser](https://github.com/radj307/cpp-file-parser)  
  Used for reading, writing, & parsing files.
- [TermAPI](https://github.com/radj307/TermAPI)  
  Used for displaying colors in the terminal, as well as other escape-sequence-related functions.
#### Other libraries
- [libunistd](https://github.com/robinrowe/libunistd)  
  Required on windows for full winsock functionality.