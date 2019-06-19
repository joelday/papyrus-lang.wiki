At this time only Fallout 4 is supported.

The runtime debugger will display live diagnostics on executing scripts and some game information. Once the debugger is attached to the game's process you will immediately be able to view any loaded scripts and all currently executing stacks.

The runtime Papyrus debugger is also capable of pausing the game's execution at user defined "breakpoints" within papyrus source code. These breakpoints are represented as a solid red dots in VS Code source files. When a breakpoint pauses the game, VS Code will display a script's properties, fields, and local variables.

## Installation
* Press `Control` + `Shift` + `P` to bring up the command palate.
* Begin typing `papyrus` and execute the `papyrus.fallout4.installDebuggerSupport` command".

# Usage
* Launch the game.
   * (Optionally) Configure the game for windowed mode to easily change focus between desktop windows.
* Once the game has launched, attach the VS Code debugger to the game's process. This can be done by one of the following ways.
   * Open the VS Code Debug sidebar and click `Start Debugging`.
   * Press `Control` + `Shift` + `P` to bring up the command palate and execute `papyrus.fallout4.attachDebugger`.


# Commands

### Install Debugger Support
Installs Papyrus debugging support for Fallout 4.
* **Command:** ``

### Attach Debugger
Attaches the Papyrus debugger to Fallout 4.
* **Command:** ``


# See Also
* [VS Code - Editor Debugging](https://code.visualstudio.com/docs/editor/debugging)
