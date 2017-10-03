## How to invoke the Sort Imports command?
There are a three options to invoke the sort imports command, they are as follows:

### Option 1 ([Command Palette](https://code.visualstudio.com/docs/editor/codebasics#_command-palette))
- Launch the [Command Palette](https://code.visualstudio.com/docs/editor/codebasics#_command-palette) via the shortcut (⇧⌘P or Ctrl+Shift+P)
- Select the 'Sort Imports' command

![Sample](https://raw.githubusercontent.com/DonJayamanne/pythonVSCode/master/images/sortImportCmd.gif)

### Option 2 ([Quick Fix](https://code.visualstudio.com/docs/languages/csharp#_quick-fixes-suggestions))
- Launch the [Quick Fix](https://code.visualstudio.com/docs/languages/csharp#_quick-fixes-suggestions) command from the Command Palette (or use the short cut ⌘. or cmd+.)
- Select the 'Sort Imports' command from the menu

**Launching the Quick Fix command from the Command Palette**  
![Sample using Quick Fix Command](https://raw.githubusercontent.com/DonJayamanne/pythonVSCode/master/images/sortImportQuickFix.gif)
   
**Launching the Quick Fix command using the keyboard shortcut**    
![Sample using Quick Fix Short Cut](https://raw.githubusercontent.com/DonJayamanne/pythonVSCode/master/images/sortImport.gif)
  

### Option 3 (Keyboard Shortcut)
- Setup a [custom keyboard](https://code.visualstudio.com/docs/customization/keybindings#_customizing-shortcuts) short cut for the command **'python.sortImports'**
- Open a python file
- Invoke the above command using the designated keyboard shortcut

## Configuration
Sorting is performed using the [isort](https://github.com/timothycrosley/isort) package.  
The sort behaviour can be configured by using the relevant isort configuration settings (https://github.com/timothycrosley/isort#configuring-isort).