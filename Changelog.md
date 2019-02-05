## Changelog

**v0.5.0** - not yet released
- complete rewrite for open-source release of EMK and EML:
  - multiple class names changed
  - natives get extracted faster (<200ms instead of >2s)
  - switch to Blueprint from Spongepowered Mixin for code injection
- new event system to react to Equilinox events
- new launch argument `-EqDir` to manually specify Equilinox installation directory
- EML doesn't have to be launched using a JRE 8 anymore (Java 11 is recommended)

**v0.4.3** - 27.01.2019
- fixed error when natives don't get extracted correctly
- renamed launch argument `-EmlCfgDir` to `-EmkLogFile`

**v0.4.2** - 04.01.2019
- new launch arguments `-EmlCfgDir="..."` and `-EmlModsDir="..."` (see 
[Wiki/Launch Arguments](https://github.com/EquilinoxModKit/Equilinox-Mod-Loader/wiki/Launch-Arguments))
- launch argument `-EquilinoxDebug` shortened to `-EqDebug`
- added menu that shows loaded mods
- *BREAKING*: methods `preInit` and `init` now have parameters

**v0.4.1** - 18.12.2018
- EmkMouse and EmkKeyboard not considered experimental anymore (moved to package `input`)
- hid Equilinox debug output (use `-EquilinoxDebug` to show)
- fixed emk.log location to always be in Equilinox installation directory
- `init` method is now functional
- *BREAKING*: added new parameter `thumbnail` to ModInfo annotation (see javadoc)

**v0.4.0** - 17.12.2018
- improved log and extended log output
- added missing javadoc to `LoggerUtil`, `EmkMouse` and `EmkKeyboard`
- `EmkKeyboard` and `EmkMouse` should be working
- new launch argument `-EquilinoxDebug` to show hidden Equilinox log
- internal re-write of the launcher

**v0.3.4** - 16.12.2018
- mod loader finds Equilinox executable in most standard directories
- problem finding natives on Linux resolved
