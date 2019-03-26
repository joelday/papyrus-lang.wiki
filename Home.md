Welcome to the papyrus-lang wiki!

# Quick Start
* Install the Creation Kit for Fallout 4, Skyrim, or Skyrim SE.
* Ensure that the `installPath` settings are correct.

# Configuration
The extension will attempt to automatically detect your game installation directories by reading the windows registry.
This may also be changed with the `installPath` setting.

By default, the global Papyrus configurations will be read from the Creation Kit's initialization file (ini).
These Creation Kit ini settings will be used unless otherwise provided with a Papyrus Project file (ppj).

Setting | Description | Default
--- | --- | ---
`papyrus.fallout4.enabled` | Enables or disables the Fallout 4 Papyrus language features. | true
`papyrus.fallout4.creationKitIniFiles` | The Creation Kit initialization files to use. | "CreationKit.ini", "CreationKitCustom.ini"
`papyrus.fallout4.installPath` | The Fallout 4 install directory to use. | C:\Program Files (x86)\Steam\steamapps\common\Fallout 4\
`papyrus.skyrim.enabled` | Enables or disables the Skyrim Papyrus language features. | true
`papyrus.skyrim.creationKitIniFiles` | The Creation Kit initialization files to use. | SkyrimEditor.ini
`papyrus.skyrim.installPath` | The Fallout 4 install directory to use. | C:\Program Files (x86)\Steam\steamapps\common\Skyrim\
`papyrus.skyrimSpecialEdition.enabled` | Enables or disables the Skyrim SE Papyrus language features. | true
`papyrus.skyrimSpecialEdition.creationKitIniFiles` | The Creation Kit initialization files to use. | "CreationKit.ini", "CreationKitCustom.ini"
`papyrus.skyrimSpecialEdition.installPath` | The Fallout 4 install directory to use. | C:\Program Files (x86)\Steam\steamapps\common\Skyrim Special Edition\

## Creation Kit
The extension will use configurations added by CK's ini files.
The following are supported for each game.

Game | Setting | Description | Default
--- | --- | --- | ---
Fallout 4 | `sScriptSourceFolder` | The current project's papyrus import folder. | .\Data\Scripts\Source\User\
Fallout 4 | `sAdditionalImports` | A semicolon delimted list of additional papyrus import folders. | $(source);.\Data\Scripts\Source\Base\
Fallout 4 | `sCompilerPath` | The directory path to the Papyrus compiler. |
Fallout 4 | `sScriptCompiledFolder` | The output directory for compiled Papyrus scripts. |
Skyrim | `sScriptSourceFolder` | The papyrus source file directory. | .\Data\Scripts\Source\
Skyrim | `sCompilerPath` | The directory path to the Papyrus compiler. |
Skyrim | `sScriptCompiledFolder` | The output directory for compiled Papyrus scripts. |
Skyrim SE | `sScriptSourceFolder` | The papyrus source file directory. | .\Data\Source\Scripts\
Skyrim SE | `sCompilerPath` | The directory path to the Papyrus compiler. |
Skyrim SE | `sScriptCompiledFolder` | The output directory for compiled Papyrus scripts. |


# Features
This extension has some features.

# Syntax Highlighting
Papyrus syntax highlighting will colorize source code symbols such as types, operators, literals, functions, events, etc.
The syntax highlighting will support popular color themes such as Monokai, One Dark, or any other

## IntelliSense
Papyrus IntelliSense provides intelligent code completions based on language semantics and an analysis of your source code.
If the language service knows possible completions, the IntelliSense suggestions will pop up as you type.
If you continue typing characters, the list of members (variables, methods, etc.) is filtered to include only members containing your typed characters.
Pressing `Tab` or `Enter` will insert the selected member.

You can customize your IntelliSense experience with [settings and key bindings](https://code.visualstudio.com/docs/editor/intellisense#_customizing-intellisense).


## Linting and Corrections (Problems)
etc, etc
