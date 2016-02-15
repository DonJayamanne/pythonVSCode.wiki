# Python Version

At the moment shebang is not supported.
Until then the version of python used for standard editor functions (intellisense, linting, formatting, etc.) and debugging needs to be configured individually.

The same python interpreter is used for intellisense, autocomplete, linting, formatting, etc. (everything other than debugging). The standard interpreter used is the first "python" interpreter encountered in the current path.
If a different version is to be used, this can be configured in one of two ways:

* Configure the path to the python interpreter in the User Settings (File->Preferences->User Settings) as follows.
Ensure to specify the fully qualified name of the python executable.
```json
"python.pythonPath": "c:/python27/python.exe"
```
* Configure the path to the python interpreter in the Workspace Settings (File->Preferences->Workspace Settings) as follows. Ensure to specify the fully qualified name of the python executable.
```json
"python.pythonPath": "c:/python27/python.exe"
```
