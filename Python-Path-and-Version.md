# Python Path and Version

At the moment shebang is supported only on Windows.
Until then the version of python used for standard editor functions (intellisense, linting, formatting, etc.) and debugging needs to be configured individually.

###Paths
All samples provided here are for windows.   
However Mac/Linux paths are also supported.

### Python Version used for Intellisense, Autocomplete, Linting, Formatting, etc
The same python interpreter is used for intellisense, autocomplete, linting, formatting, etc. (everything other than debugging). The standard interpreter used is the first "python" interpreter encountered in the current path.
If a different version is to be used, this can be configured in one of two ways:

* Configure the path to the python interpreter in the **User Settings file (settings.json)** as follows.    
Ensure to specify the fully qualified name of the python executable.
```json
"python.pythonPath": "c:/python27/python.exe"
```
* Configure the path to the python interpreter in the **Workspace Settings file (settings.json)** as follows.     
Ensure to specify the fully qualified name of the python executable.
```json
"python.pythonPath": "c:/python27/python.exe"
```

### Python Version used for debugging
Details on configuration settings for debugging can be found here [Debugging](https://github.com/DonJayamanne/pythonVSCode/wiki/Debugging).    
Simply provide the fully qualified path to the python executable in the "python" setting within the configuration settings in the **launch.json** file as follows:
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

### Virtual Environments
Virtual Environments are supported and configuring the settings.json and launch.json can be a little tricky to get everything working.
Please follow the instructions in [Virtual Environment](https://github.com/DonJayamanne/pythonVSCode/wiki/Virtual-Environments) page.