## Scripts

All Test Scripts must be created as .yaml files and placed under artefacts/scripts folder. 
Test Script yaml file contains two sections
1. name: Name of the test script
2. steps: Steps required to execute the test script

Each test step contains an Action to perform on an Object with a Test Data. Action, Object and Test data are mandatory to define and they should be separated by space. If the Object details or Test data is not applicable for an action, NA should be mentioned. If any of these is missed, the script will throw an error.

`Syntax: Action ObjectDetails TestData`
`Example: Input Login-username username`



