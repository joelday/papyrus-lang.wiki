Welcome to the papyrus-lang wiki!

# Quick Start
* Install the Creation Kit for Fallout 4, Skyrim, or Skyrim SE.
* Open the VS Code settings manager and ensure that the `installPath` settings are correct.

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
`papyrus.skyrim.installPath` | The Skyrim install directory to use. | C:\Program Files (x86)\Steam\steamapps\common\Skyrim\
`papyrus.skyrimSpecialEdition.enabled` | Enables or disables the Skyrim SE Papyrus language features. | true
`papyrus.skyrimSpecialEdition.creationKitIniFiles` | The Creation Kit initialization files to use. | "CreationKit.ini", "CreationKitCustom.ini"
`papyrus.skyrimSpecialEdition.installPath` | The Skyrim SE install directory to use. | C:\Program Files (x86)\Steam\steamapps\common\Skyrim Special Edition\

## Creation Kit
The extension will use Papyrus configurations added to the Creation Kit's ini files.
Read more about the Papyrus ini settings for [Fallout 4](https://www.creationkit.com/fallout4/index.php?title=INI_Settings_(Papyrus)) and [Skyrim](https://www.creationkit.com/index.php?title=INI_Settings_(Papyrus)) on the Creation Kit website.

The following ini settings are supported for each game.

Game | Setting | Description | Default
--- | --- | --- | ---
| Fallout 4 | `[Papyrus]`
CreationKit.ini | `sScriptSourceFolder` | The current project's papyrus import folder. These scripts will be compiled. | .\Data\Scripts\Source\User\
CreationKit.ini | `sAdditionalImports` | A semicolon delimited list of additional papyrus import folders. | $(source);.\Data\Scripts\Source\Base\
CreationKit.ini | `sCompilerFolder` | The directory path to the Papyrus compiler. |
CreationKit.ini | `sScriptCompiledFolder` | The output directory for compiled Papyrus scripts. |
| Skyrim | `[Papyrus]`
SkyrimEditor.ini | `sScriptSourceFolder` | The papyrus source file directory. These scripts will be compiled. | .\Data\Scripts\Source\
SkyrimEditor.ini | `sCompilerFolder` | The directory path to the Papyrus compiler. |
SkyrimEditor.ini | `sScriptCompiledFolder` | The output directory for compiled Papyrus scripts. |
| Skyrim Special Edition | `[Papyrus]`
CreationKit.ini | `sScriptSourceFolder` | The papyrus source file directory. These scripts will be compiled. | .\Data\Source\Scripts\
CreationKit.ini | `sCompilerFolder` | The directory path to the Papyrus compiler. |
CreationKit.ini | `sScriptCompiledFolder` | The output directory for compiled Papyrus scripts. |

## Papyrus Projects
A Papyrus Project file (ppj) can be used to specify compiler configurations for individual projects.
Read more about [Papyrus Projects](https://www.creationkit.com/fallout4/index.php?title=Papyrus_Project) on the Creation Kit website.

# Features
This extension supports several advanced features that developers are accustomed to in other language IDEs.
Read more about the Papyrus compiler for [Fallout 4](https://www.creationkit.com/fallout4/index.php?title=Papyrus_Compiler_Reference) and [Skyrim](https://www.creationkit.com/index.php?title=Papyrus_Compiler_Reference) on the Creation Kit website.

## Syntax Highlighting
The Papyrus syntax highlighting supports VS Code color themes.
Syntax highlighting will colorize source code symbols such as types, operators, literals, functions, events, etc.

## IntelliSense
Papyrus IntelliSense is an intelligent service based on language semantics and an analysis of your source code.
To increase productivity, the language service will make suggestions for possible code completions as you type.
The Papyrus IntelliSense will understand source code in the correct scope and context.
This includes scripts imported from other projects or members inherited from a parent script such as functions, events, and properties.
If you continue typing characters, the list of members (variables, methods, etc.) is filtered to include only members containing your typed characters.
Pressing `Tab` or `Enter` will insert the selected member.

You can customize your IntelliSense experience with [settings and key bindings](https://code.visualstudio.com/docs/editor/intellisense#_customizing-intellisense).

## Linting and Corrections
The extension will validate source code against the Papyrus Compiler and report any problems.
When a compilation error is encountered the invalid code will be underlined in the editor and appear as an entry in the VS Code Problems view.
Some of the common Papyrus compiler errors for [Fallout 4](https://www.creationkit.com/fallout4/index.php?title=Papyrus_Compiler_Errors) and [Skyrim](https://www.creationkit.com/index.php?title=Papyrus_Compiler_Errors) can be found on CreationKit.com
