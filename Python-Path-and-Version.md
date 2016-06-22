# Python Path and Version

At the moment shebang is supported only on Windows.
Until then the version of python used for standard editor functions (intellisense, linting, formatting, etc.) and debugging needs to be configured individually.

### Python Version used for Intellisense, Autocomplete, Linting, Formatting, etc
The same python interpreter is used for intellisense, autocomplete, linting, formatting, etc. (everything other than debugging). The standard interpreter used is the first "python" interpreter encountered in the current path.

If a specific version is to be used, then configure the path to the python interpreter in the **User or Workspace Settings file (settings.json)** as follows.    
Ensure to specify the fully qualified name of the python executable (Mac and Linux supported).
```json
"python.pythonPath": "c:/python27/python.exe"
```

## Virtual Environments
There are two approaches to to getting this extension working in a particular Virtual Environment.

### Option 1<a name="option2v"></a>: Ensure the path to the python interpreter is set in python.pythonPath as defined previously.
```json
{
    "python.pythonPath": "/home/xxx/dev/ala/venv/bin/python"
}
```
**Finally, restart VS Code, necessary for intellisense to work (future release will not require a restart)**  
**Ensure the libraries/modules you plan on using for linting are also installed within this virtual environment.**

### Option 2<a name="option1v"></a>: Activate the Virtual Environment from your Terminal/Command Window and then launch VS Code.
1. **Ensure none of the Python paths are configured in the settings.json file (leave them to their defaults).**
2. Open your terminal (command) window and activate the relevant Python environment
3. **Close all instances of VS Code**  
3. Next, launch VS Code from that same terminal (command window) session  
```
(venv) ter@minal:~$ code .
```

### Python Version used for debugging
Details on configuration settings for debugging can be found here [Debugging](https://github.com/DonJayamanne/pythonVSCode/wiki/Debugging).    

Configuring the version of the python executable is identical to the previous steps.  
**However** instead of configuring the path in the settings file, you will instead be configuring the path in the launch.json file.

Once again, this is optional. If you have launched the VS Code from within the activated virtual environment, then this isn't necessary.

```json
{
    "name": "Python",
    "type": "python",
    "request": "launch",
    "stopOnEntry": true,
    "program": "${file}",
    "pythonPath": "c:/python27/python.exe",
    "debugOptions": [
        "WaitOnAbnormalExit",
        "WaitOnNormalExit",
        "RedirectOutput"
    ]
}
```