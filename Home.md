<img align="right" width="128" height="128" src="https://joelday.gallerycdn.vsassets.io/extensions/joelday/papyrus-lang-vscode/2.10.0/1560760738679/Microsoft.VisualStudio.Services.Icons.Default">

You can now write mods for Fallout 4 and Skyrim with the aid of modern code editing features such as code completion, jump to definition, hover, symbol search and live updated diagnostics.

If your question is not covered here then consider visiting the [Issue Tracker](https://github.com/joelday/papyrus-lang/issues) or join us on [Discord](https://discord.gg/E4dWujQ).

# Quick Start
1. Install the Creation Kit for a supported game.
2. After installation, the extension will automatically detect your game installation directories by reading the windows registry.
3. Open the folder containing your project. Note that the extension requires a **directory workspace**.
4. Optionally, configure any [[Settings]] for the *Papyrus Language* extension.

# Features
This extension supports several advanced features that developers are accustomed to in other language IDEs.

| Feature                 | Skyrim | Skyrim SE | Fallout 4 |
| ----------------------- | ------ | --------- | --------- |
| [[Language Definition]] | Yes    | Yes       | Yes       |
| [[Static Analysis]]     | Yes    | Yes       | Yes       |
| [[Smart Completion]]    | Yes    | Yes       | Yes       |
| [[Refactoring Support]] | Yes    | Yes       | Yes       |
| [[Compiler Support]]    | No     | No        | No        |
| [[Debugger Support]]    | No     | No        | Yes       |

# Views
| Name                   | Documentation|
| ---------------------- | -------------------- |
| Extension Activity Bar |                      |
| Project Explorer       | [[Settings]]         |
| Symbol Outline         | [[Static Analysis]]  |
| Debug View             | [[Debugger Support]] |

# Settings
* [[papyrus.skyrim.enabled|Settings#papyrusskyrimenabled]]
* [[papyrus.skyrim.installPath|Settings#papyrusskyriminstallpath]]
* [[papyrus.skyrim.creationKitIniFiles|Settings#papyrusskyrimcreationkitinifiles]]
* [[papyrus.skyrimSpecialEdition.enabled|Settings#papyrusskyrimspecialeditionenabled]]
* [[papyrus.skyrimSpecialEdition.installPath|Settings#papyrusskyrimspecialeditioninstallpath]]
* [[papyrus.skyrimSpecialEdition.creationKitIniFiles|Settings#papyrusskyrimspecialedition]]
* [[papyrus.skyrimSpecialEdition.ignoreDebuggerVersion|Debugger Support]]
* [[papyrus.fallout4.enabled|Settings#papyrusfallout4enabled]]
* [[papyrus.fallout4.installPath|Settings#papyrusfallout4installpath]]
* [[papyrus.fallout4.creationKitIniFiles|Settings#papyrusfallout4creationkitinifiles]]
* [[papyrus.fallout4.ignoreDebuggerVersion|Debugger Support]]

# Commands
* [[papyrus.searchCreationKitWiki|Static Analysis#search-creation-kit-wiki]]
* [[papyrus.fallout4.installDebuggerSupport|Debugger Support#install-debugger-support]]
* [[papyrus.fallout4.attachDebugger|Debugger Support#install-debugger]]
