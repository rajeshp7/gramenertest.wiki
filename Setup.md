## Setup
1. Create a new folder with the name "gramenertest"
2. Create a new folder with the name "artefacts" under gramenertest
2. Clone this project under the newly created folder
3. Create a python virtual environment
4. Install the dependencies using requirements.txt or setyp.py
5. Create below-mentioned folders under artefacts folder
    - scripts: Should place all the test cases(.yaml) under this folder
    - data: All test data files should be placed under this folder. The test data file should be with the same name as the test case
    - objects: object_repo.yaml should be created under this folder. All object properties of the application must be added to this file
    - results: Test execution results will be created under this folder
    - suite: test_suite.yaml should be created under this folder
6. Create config.yaml file(file details available in wiki)