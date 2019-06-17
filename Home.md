# Welcome to the Papyrus Language wiki!

![Papyrus Language Icon](https://joelday.gallerycdn.vsassets.io/extensions/joelday/papyrus-lang-vscode/2.10.0/1560760738679/Microsoft.VisualStudio.Services.Icons.Default)

If your question is not covered here then consider visiting the [Issue Tracker](https://github.com/joelday/papyrus-lang/issues) or join us on [Discord](https://discord.gg/E4dWujQ).

# Quick Start
After installation, the extension will attempt to automatically detect your game installation directories by reading the windows registry.
1. Install the Creation Kit for a supported game.
2. Open the VS Code settings manager and ensure that the `installPath` settings are correct.
3. Open the folder containing your project. The language server requires a **directory workspace**.

# Features
These sections cover editor features for the Papyrus language.
This extension supports several advanced features that developers are accustomed to in other language IDEs.

| Feature                 | Skyrim | Skyrim SE | Fallout 4 |
| ----------------------- | ------ | --------- | --------- |
| [[Language Definition]] | Yes    | Yes       | Yes       |
| [[Smart Completion]]    | Yes    | Yes       | Yes       |
| [[Static Analysis]]     | Yes    | Yes       | Yes       |
| [[Refactoring]]         | Yes    | Yes       | Yes       |
| [[Compiler Support]]    | No     | No        | No        |
| [[Debugger]]            | No     | No        | Yes       |
| [[Search Wiki]]         | Yes    | Yes       | Yes       |

## Smart Completion
These features help you to learn more about the code you're using, keep track of the parameters you're typing, and add calls to properties and methods with only a few keystrokes.

* Code Snippets
* List Members
* Member Info (Documentation Comments)
* Parameter Info
* Word Completion

Papyrus code completion uses an intelligent service based on language semantics and static analysis of your source code.

To increase productivity, the language service will make suggestions for possible code completions as you type.

The Papyrus IntelliSense will understand source code in the correct scope and context.
This includes scripts imported from other projects or members inherited from a parent script such as functions, events, and properties.

If you continue typing characters, the list of members (variables, methods, etc.) is filtered to include only members containing your typed characters.
Pressing `Tab` or `Enter` will insert the selected member.

In VS Code you can customize your IntelliSense experience with [settings and key bindings](https://code.visualstudio.com/docs/editor/intellisense#_customizing-intellisense).

## Static Analysis
* Linting & Corrections
* Go To Definition
* Peek Definition
* Find All References
* Peek References
* Code Outlining

### Linting & Corrections
The extension will validate source code with the Papyrus Compiler and report any problems as you type.
When a compilation error is encountered the invalid code will be underlined in the editor and appear as an entry in the VS Code Problems view.

Some of the common Papyrus compiler errors for [Fallout 4](https://www.creationkit.com/fallout4/index.php?title=Papyrus_Compiler_Errors) and [Skyrim](https://www.creationkit.com/index.php?title=Papyrus_Compiler_Errors) can be found on CreationKit.com

## Refactoring
Source code refactoring can improve the quality and maintainability of your project by restructuring your code without modifying the runtime behavior.
* Rename Symbol
* Change All Occurrences

#### Rename Symbol
Renaming is a common operation related to refactoring source code and VS Code has a separate Rename Symbol command (F2). Some languages support rename symbol across files. Press F2 and then type the new desired name and press Enter. All usages of the symbol will be renamed, across files.

## Compiler Support
Read more about the Papyrus compiler for [Fallout 4](https://www.creationkit.com/fallout4/index.php?title=Papyrus_Compiler_Reference) and [Skyrim](https://www.creationkit.com/index.php?title=Papyrus_Compiler_Reference) on the Creation Kit website.

## Search Creation Kit Wiki
The extension will launch the online documentation for the selected Papyrus script document symbol.
