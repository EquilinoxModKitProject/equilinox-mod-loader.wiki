## Launch Arguments
The Equilinox Mod Loader allows for different launch arguments to be set that change the mod loader's behavior. Setting launch arguments is as easy as launching the game from the command line or a script.

#### `-EmlDebug`
Enables an extended debugging mode that results in more information about the mod kit and the mod loader being printed to console and saved to the log file.

#### `-EqDebug`
Disables the code that usually hides Equilinox internal errors and debug messages that otherwise would spam the console.

#### `-EmlCfgDir`
Allows to specify the directory the log file is saved to (default is the Equilinox execution directory). Only the target directory should be specified, not a file name: `-EmlCfgDir="C:/Program Files/Steam/steamapps/common/Equilinox/log"` -> Log is saved to `C:/Program Files/Steam/steamapps/common/Equilinox/log/emk.log`.

#### `-EmlModsDir`
Allows to specify the mods directory (default is the Equilinox execution directory + `/mods`). E.g.: `-EmlModsDir="C:/Program Files/Steam/steamapps/common/Equilinox/mods2"`