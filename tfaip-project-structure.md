# tfaip Project Structure
tfaip follows the structure of a basic python package

* **benchmark**: Location for benchmarks, e.g. to measure data pipeline processing times, evaluate multiprocessing, ...
* **test**: Location for tests of the base classes but also the scenarios
* **tfaip**: Location of the actual python files. The tfaip directory comprises all python code relevant for "shipping" (no tests, no benchmarks) and has the following sub-dirs:
    * **base**: location of all base modules: `data`, `lav`, `model`, `scenario`, `trainer`
    * **scenario**: Location of the base scenarios (tutorial)
    * **scripts**: python scripts for command line usage of tfaip
    * **util**: general utility methods
* **.drone.yml**: Drone config for automated tests
* **requirements.txt**: Pip requirements of the projects
* ...