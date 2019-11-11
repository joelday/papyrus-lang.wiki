You can now write mods for Skyrim and Fallout 4 with the aid of modern code editing features such as Intellisense, Jump to Definition, Symbol Search, and live updated diagnostics.

New to VS Code?
To get the most out of [Visual Studio Code](Glossary#visual-studio-code-vs-code), start by reviewing a few introductory topics in the [VS Code Documentation](https://code.visualstudio.com/docs).
Do you already use another [IDE](Glossary#integrated-development-environment-ide) for Papyrus development?
Read about [what VS Code has to offer](Questions#what-does-vs-code-offer-out-of-the-box) to see why the switch is worth it.

If your question is not covered here then consider visiting the [Issue Tracker](https://github.com/joelday/papyrus-lang/issues) or join us on [Discord](https://discord.gg/E4dWujQ).

# Quick Start
A quick start for the *Papyrus Language* extension covering requirements, installation, and [configuration](Configurations).

#### Requirements
The *Papyrus Language* extension has flexible requirements.
If you have ever modded the game before then you likely already meet these requirements.
See also the [Questions](Questions#what-do-i-need-to-have-in-order-to-use-this) page.

1. Have a supported [game installed](Game#installation) such as Skyrim or Fallout 4.
2. Have the [Creation Kit installed](Creation-Kit#installation) and included [base scripts](Glossary#base-script) extracted. The *Creation Kit* requires a supported game to be installed.
3. **Optionally** have [xSE](Glossary#script-extender-xse-skse-f4se) installed for [Debugging](Debugging) support.

#### Installation
The *Papyrus Language* extension installs with ease.

**Click Here:** [https://marketplace.visualstudio.com/items?itemName=joelday.papyrus-lang-vscode](https://marketplace.visualstudio.com/items?itemName=joelday.papyrus-lang-vscode)

1. Meet the [requirements](Home#requirements) for this extension.
2. To install the *Papyrus Language* extension, open the [VS Code Extensions View](https://code.visualstudio.com/docs/editor/extension-gallery) and search for **Joel Day's** `Papyrus`.
3. **Open your Papyrus source files and begin coding.** Optionally, customize [Configurations](Configurations) for the *Papyrus Language* extension. After installation, the extension will automatically detect your game directories by reading the windows registry.


# Features
This extension supports several advanced features that developers are accustomed to in other language [IDEs](Glossary#integrated-development-environment-ide).

| Feature                                    | Skyrim | Skyrim SE | Fallout 4 |
| ------------------------------------------ | ------ | --------- | --------- |
| [Language Definition](Language-Definition) | Yes    | Yes       | Yes       |
| [Static Analysis](Static-Analysis)         | Yes    | Yes       | Yes       |
| [IntelliSense](IntelliSense)               | Yes    | Yes       | Yes       |
| [Refactoring](Refactoring)                 | Yes    | Yes       | Yes       |
| [Compilation](Compilation)                 | Yes    | Yes       | yes       |
| [Debugging](Debugging)                     | No     | Yes       | Yes       |


# Settings
These are all the settings provided by the *Papyrus Language* extension.
Read more about using [VS Code Settings](https://code.visualstudio.com/docs/getstarted/settings).
* [papyrus.skyrim.enabled](Configurations#papyrusskyrimenabled)
* [papyrus.skyrim.installPath](Configurations#papyrusskyriminstallpath)
* [papyrus.skyrim.creationKitIniFiles](Configurations#papyrusskyrimcreationkitinifiles)
* [papyrus.skyrimSpecialEdition.enabled](Configurations#papyrusskyrimspecialeditionenabled)
* [papyrus.skyrimSpecialEdition.installPath](Configurations#papyrusskyrimspecialeditioninstallpath)
* [papyrus.skyrimSpecialEdition.creationKitIniFiles](Configurations#papyrusskyrimspecialedition)
* [papyrus.skyrimSpecialEdition.ignoreDebuggerVersion](Debugging)
* [papyrus.fallout4.enabled](Configurations#papyrusfallout4enabled)
* [papyrus.fallout4.installPath](Configurations#papyrusfallout4installpath)
* [papyrus.fallout4.creationKitIniFiles](Configurations#papyrusfallout4creationkitinifiles)
* [papyrus.fallout4.ignoreDebuggerVersion](Debugging)


# Commands
These are all the commands provided by the *Papyrus Language* extension.
Read more about using commands with the [VS Code Command Palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette).
* [View Papyrus Assembly](Debugging)
* [Focus on Project Explorer View](Workspace)
* [papyrus.searchCreationKitWiki](Static-Analysis#search-creation-kit-wiki)
* [papyrus.fallout4.installDebuggerSupport](Debugging#install-debugger-support)
* [papyrus.fallout4.attachDebugger](Debugging#attach-debugger)
