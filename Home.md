# Welcome to the Papyrus Language wiki!

![Papyrus Language Icon](https://joelday.gallerycdn.vsassets.io/extensions/joelday/papyrus-lang-vscode/2.10.0/1560760738679/Microsoft.VisualStudio.Services.Icons.Default)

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
| Search Wiki             | Yes    | Yes       | Yes       |

# Settings
| Name                                               | Documentation|
| -------------------------------------------------- | -------------------- |
| `papyrus.skyrim.enabled`                             | [[Settings#PapyrusSkyrimEnabled]]         |
| `papyrus.skyrim.installPath`                         | [[Settings#PapyrusSkyrimInstallPath]]         |
| `papyrus.skyrim.creationKitIniFiles`                 | [[Settings#PapyrusSkyrimCreationKitIniFiles]]         |
| `papyrus.skyrimSpecialEdition.enabled`               | [[Settings#PapyrusSkyrimSpecialEditionEnabled]]         |
| `papyrus.skyrimSpecialEdition.installPath`           | [[Settings#PapyrusSkyrimSpecialEditioninstallPath]]         |
| `papyrus.skyrimSpecialEdition.creationKitIniFiles`   | [[Settings#PapyrusSkyrimSpecialEdition]]         |
| `papyrus.skyrimSpecialEdition.ignoreDebuggerVersion` | [[Debugger Support]] |
| `papyrus.fallout4.enabled`                           | [[Settings#PapyrusFallout4Enabled]]         |
| `papyrus.fallout4.installPath`                       | [[Settings#PapyrusFallout4InstallPath]]         |
| `papyrus.fallout4.creationKitIniFiles`               | [[Settings#PapyrusFallout4CreationKitIniFiles]]         |
| `papyrus.fallout4.ignoreDebuggerVersion`             | [[Debugger Support]] |

# Commands
| Name                                        | Documentation|
| ------------------------------------------- | -------------------- |
| `papyrus.searchCreationKitWiki`           | [[Static Analysis]]  |
| `papyrus.fallout4.installDebuggerSupport` | [[Debugger Support]] |
| `papyrus.fallout4.attachDebugger`         | [[Debugger Support]] |

# Views
| Name                   | Documentation|
| ---------------------- | -------------------- |
| Extension Activity Bar |                      |
| Project Explorer       | [[Settings]]         |
| Symbol Outline         | [[Static Analysis]]  |
| Debug View             | [[Debugger Support]] |
