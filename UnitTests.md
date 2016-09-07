The following Unit Test frameworks are supported: 
* [UnitTests](https://docs.python.org/2/library/unittest.html) (Unit Testing framework built into Python)
* [Nose](http://nose.readthedocs.io/en/latest/)
* [PyTest](http://docs.pytest.org/en/latest/)

## Prerequisites
### Select and Enable a Test Framework
- If using [Nose](http://nose.readthedocs.io/en/latest/) or [PyTest](http://docs.pytest.org/en/latest/), then ensure this test framework is installed in the [currently configured Python interpreter](https://github.com/DonJayamanne/pythonVSCode/wiki/Python-Path-and-Version#python-version-used-for-intellisense-autocomplete-linting-formatting-etc).
- If not installed [errors would be displayed](#Troubleshooting (Errors)) in the ```Python Test Log``` output panel. 

### Select and Enable a Test Framework
UnitTests are turned off by default. Unit Testing of Python code is supported by enabling one of the above Unit Tests via the [user or workspace settings files (settings.json)](https://code.visualstudio.com/docs/customization/userandworkspace#_creating-user-and-workspace-settings), as follows: 

- Open the user or workspace settings file (settings.json) 
- Pick a unit test framework and enable **one** of them as follows:
```json
// Place your settings in this file to overwrite default and user settings.
{
    "python.unitTest.pyTestEnabled": true,
    "python.unitTest.unittestEnabled": false,
    "python.unitTest.nosetestsEnabled": false
``` 
Note: Use the value ```true``` to enable a particular unit test framework and ```false``` to disable.

## Discovering Unit Tests   
Provided one of the unit test frameworks have been [enabled](#Select and Enable a Test Framework), the Visual Studio code will automatically discover unit tests as soon as you open a Python file. 
You could optionally invoke this process manually by executing the command ```Python: Discover Unit Tests``` from the [command palette](https://code.visualstudio.com/docs/editor/codebasics#_command-palette).

Once tests have been successfully discovered, a status bar item ```Run Tests``` should appear at the bottom.

### Manually discovering the Unit Tests
![Discover Tests](https://github.com/DonJayamanne/pythonVSCode/blob/master/images/tests/discoverTest.png?raw=true)

## Troubleshooting (Errors)
- Errors encountered whilst running or discovering tests will be displayed in the ```Python Test Log``` output panels
- The ```Python Test Log``` output panel will be displayed along with other [output panels](https://code.visualstudio.com/docs/editor/tasks#_output-window-behavior)

![Discover Tests](https://github.com/DonJayamanne/pythonVSCode/blob/master/images/tests/errors.png?raw=true)

## Running Tests
Tests can be run (executed) a number of ways. 
1. Click the ```Run Tests``` statusbar button and select any one of the options such as ```Run All Tests``` in the subsequent list of options displayed.   
2. Select a file from the explorer and from the context menu select ```Run Unit Tests```  
3. Open a test file and click the ```Test``` code lens.  

### For further (advanced) options and details on running tests, go [here].

![Discover Tests](https://github.com/DonJayamanne/pythonVSCode/blob/master/images/tests/options.png?raw=true)

## [More Options](https://github.com/DonJayamanne/pythonVSCode/wiki/Unitest:-Advanced-Options)

## [unittest Framework](https://github.com/DonJayamanne/pythonVSCode/wiki/unitest-(Standard-Unit-testing)-Framework)
