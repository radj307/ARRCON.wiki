This allows you to call `ARRCON.exe` from anywhere you open a terminal, or from scripts, without having to specify the absolute filepath.  
_Note: If you already had a terminal open, you will have to close & re-open it to update its environment._

### __Windows__
There are a few ways to accomplish this; I'll be covering the most common.
#### Using the Windows GUI
1. Press Win+R to open the run dialog, then paste the following and press enter:  
   `rundll32.exe sysdm.cpl,EditEnvironmentVariables`
2. Under "User variables for ..." select ___Path___, then click ___Edit...___ -> ___New___ & paste the path to the directory containing `ARRCON.exe`  
   For example, if you placed the executable here: `X:\bin\ARRCON.exe`, you would put `X:\bin` on your path.  

#### Using a PowerShell Profile
You can export an updated PATH variable by using your PowerShell Profile.  
This also applies to PowerShell Core running on platforms other than Windows, but I don't really know why you'd do that.  

First, get the location of your profile by using this command: `echo $PROFILE`  
Then open the file in a text editor of your choice, and add this line:
```ps1
$env:Path += ";<DIRECTORY>"
```
Replace `<DIRECTORY>` with the absolute path of the directory where ARRCON is located.  


### __Linux__
I'd recommend just placing the executable somewhere that is already on your path, such as `/usr/local/bin` as modifying the path permanently requires modifying the shell configuration files.  
_If you want to anyway:_
1. Choose whether you want all users to be able to use the program, or just your current user.
  - Current User:  
    Use `~/.bashrc` for ___\<SHELL_CFG_FILE\>___ in the command below.
  - All Users:  
    Use `/etc/environment`, `/etc/profile`, or `/etc/bash.bashrc` for ___\<SHELL_CFG_FILE\>___ in the command below.
2. Use `echo "export PATH="<DIRECTORY>:$PATH"" >> <SHELL_CFG_FILE>`  
   _Make sure to replace __`<DIRECTORY>`__ with the directory where the RCON program is located._
