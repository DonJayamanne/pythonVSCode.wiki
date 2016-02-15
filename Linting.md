#Linting
Linting within the extension is supported on the following three:
* pylint (this is the default linter used)
* pep8
* flake8

### Enable/Disable Linting
**By default linting is enabled and uses pylint.**    
If you wish to turn this off, you could do so either in the User Settings or the Workspace Settings file.   
Enabling/disabling could be done by configuring the following property in either one of (User or Workspace settings file) as follows:    
```json
"python.linting.enabled": true
```

**The extension will run the linter as changes are made.**   
If this is deemed annoying, this can easily be turned off, once again either within the User or Workspace Settings files with the following configuration change:    
```json
"python.linting.lintOnTextChange": false
```

**The extension will run the linter when ever a file is saved.**   
This can easily be turned off, once again either within the User or Workspace Settings files with the following configuration change:    
```json
"python.linting.lintOnSave": false
```
