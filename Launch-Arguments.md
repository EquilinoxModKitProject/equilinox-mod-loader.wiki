## Launch Arguments

##### `-EmlDebug`
Enables an extended logging mode that prints more information to the `eml.log` file.<br>
*Debug print: `[LaunchHelper] Extended debugging enabled`*

##### `-EqDebug`
Shows hidden Equilinox debug messages and errors. These messages will only show when executing the mod loader from command line or an  IDE and are 
not written to the log file.<br>
*Debug print: `[LaunchHelper] Equilinox debugging enabled`*

##### `-EqDir`
In combination with an absolute path to a directory, allows the location of the Equilinox installation directory to be set manually. If not 
specified further log file, natives and mods directory will be created in this folder.<br>
*Debug print: `[LaunchHelper] Equilinox directory manually set to 'PATH'`*

##### `-EmkLogFile`
In combination with an absolute path to a file, allows the location of the `emk.log` file to be changed.<br>
*Debug print: `[LaunchHelper] Log file manually set to 'PATH'`*

##### `-EmlNativesDir`
In combination with an absolute path to a directory, allows the location of where natives get extracted to and used from to be changed.<br>
*Debug print: `[LaunchHelper] Natives directory manually set to 'PATH'`*

##### `-EmlModsDir`
In combination with an absolute path to a directory, allows the location of the directory which is searched for mods to be changed.<br>
*Debug print: `[LaunchHelper] Mods directory manually set to 'PATH'`*

---

##### Launching a Jar with extra Launch Arguments
Open a command prompt window on Windows or a terminal window on Linux and macOS and type `java -jar "PATH_TO_JAR" ARGUMENTS`. Launch arguments start 
with a hyphen and have to be separated by a space; launch arguments that require a file or directory path to be specified are used like this: 
`ARGUMENT="PATH"`. Hit enter to start the Jar. You can verify if a launch argument has been applied correctly by checking if its debug message was
printed.
