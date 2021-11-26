This allows you to call `ARRCON.exe` from anywhere you open a terminal, or from scripts, without having to specify the absolute filepath.  
_Note: If you already had a terminal open, you will have to close & re-open it to update its environment._

### __Windows__
1. Press __Win+R__ to open the run dialog, then paste the following and press enter:  
   `rundll32.exe sysdm.cpl,EditEnvironmentVariables`
2. Under _User variables for \<USERNAME\>_, select _Path_, then click _Edit..._ -> _New_ & paste the path to the directory containing `ARRCON.exe`

   For example, if you placed the executable here: `X:\bin\ARRCON.exe`, you would put `X:\bin` on your path.  

### __Linux__
I'd recommend just placing the executable somewhere that is already on your path, such as `/usr/local/bin` as modifying the path permanently requires modifying the shell configuration files.  
_If you want to anyway:_
1. Choose whether you want all users to be able to use the program, or just your current user.
  - Current User:  
    Use `~/.bashrc` for ___\<SHELL_CFG_FILE\>___ in the command below.
  - All Users:  
    Use `/etc/environment` or `/etc/profile` for ___\<SHELL_CFG_FILE\>___ in the command below.
2. Use `echo "export PATH="<RCON_PATH>:$PATH"" >> <SHELL_CFG_FILE>`  
   _Make sure to swap __\<RCON_PATH\>__ with the directory where the RCON program is located._
