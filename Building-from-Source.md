# Building ARRCON From Source
Building ARRCON from source is a relatively painless process, and is automated with git submodules.  

## 1.  External Dependencies
- CMake v3.22 or newer
- A C++ Compiler
  - I use MSVC 17.0 on windows, and gcc 10 on Linux.
    You can use any compiler you want, so long as it is compatible with C++20 features, like concepts & `constexpr` `std::string`.


## 2.  Library Dependencies
### If you're building from source as a user, you can skip this step as the process is automated with git.

- [307lib](https://github.com/radj307/307lib)   

The __Windows__ version requires an additional library:

- [libunistd](https://github.com/robinrowe/libunistd)  

Submodules for both are included in the repository, and will automatically be cloned in step 3.


## 3.  Generating the Build Files with CMake

### Short Version

You can use this one-liner command to quickly clone & build the project files in the current working directory.
`git clone https://github.com/radj307/ARRCON && cd ARRCON && git submodule update --init --recursive && cmake -S . -B out`

You can then skip to [part 4](https://github.com/radj307/ARRCON/wiki/Building-from-Source#4--building-the-executable).

### Long Version

Using your preferred terminal _(or git client)_, `cd` to a workspace directory of your choice, then enter the following commands:  
1. First, we'll need a copy of the source code:   
   `git clone https://github.com/radj307/ARRCON && cd ARRCON`  
   
2. Next we'll need to download the dependencies:  
`git submodule update --init --recursive`  
_Note: If you're using __Linux__ or __macOS__, you can use this command instead:_ `git submodule update --init --recursive 307lib`  

 3. Finally, we'll build the executable for your OS using `cmake-gui`:  
 Open `cmake-gui`:  
 ![](https://i.imgur.com/grrERPy.png)  
 If you're using CMake CLI, I'll assume you already know what you're doing & won't spend time writing the same guide twice.  

 4. Enter the path to the root `ARRCON` directory in "Where is the source code"  
 ![](https://i.imgur.com/OQaqX5h.png)  

 5. Create a build output directory: `ARRCON/out`, and enter its location in "Where to build the binaries"  
 ![](https://i.imgur.com/lHjZhUP.png)  

 6. Next, click __Configure__ and select a compiler.  
 ![](https://i.imgur.com/VMH1ZCg.png)  
 ![](https://i.imgur.com/HXLZYI3.png)  
 Once the configuring step is complete, you should see this message:  
 ![](https://i.imgur.com/oHwS6sG.png)  
 You can ignore any warnings that appear, so long as they aren't errors.  

 7. Click __Generate__ to generate the project files using your compiler.  
 ![](https://i.imgur.com/ugIeKWh.png)  

 8. Now we'll open the generated project files using whichever generator you chose in step 6.   
 ![](https://i.imgur.com/RDY6aNL.png)  

 9. Open the project and compile it using your preferred compiler.  


## 4.  Building the Executable
This section assumes that you are familiar with compiling C++ code, unless you're using Visual Studio.  

### Visual Studio
 1. Switch the configuration to ___Release___ or ___MinSizeRel___  
 ![](https://i.imgur.com/NyRYh2s.png)  
 2. Then R+Click on the ARRCON project in the solution explorer, and select "Build"  
 ![](https://i.imgur.com/XWkK5WU.png)  
 3. The generated executable will be located in this subdirectory: `out/build/<CONFIGURATION>/ARRCON/`  


