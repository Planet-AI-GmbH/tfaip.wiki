There are two options to create a new scenario using `tfaip`:
* Internal: create the code withing the `tfaip`-project
* External: create a custom project and install `tfaip` in the venv

In both cases you need the same setup of files and classes, just the file location differs.

### Internal
Add a subdirectory to `scenario` with a proper scenario name. This directory is the name of the scenario.

### External
[Install](https://github.com/Planet-AI-GmbH/tf2_aip_base/wiki/Install#user-content-setup-tfaip-in-the-venv-optional) `tfaip` to the venv.
You can use tfaip from any other project. To use the `tfaip`-scripts add the path to your root scenario directory to `TFAIP_SCENARIOS` environment variable. Hereby, `tfaip` will find and add your scenarios.

## Scenario directory
The scenario directory must contain at least three files:
* `scenario.py` which defines the basic scenario information
* `model.py` which defines the model (neural net)
* `data.py` which defines the input data pipeline of the model

Have a look in the [tutorials](https://github.com/Planet-AI-GmbH/tf2_aip_base/tree/master/tfaip/scenario/tutorial) showing how to set everything up for MNIST.
* The *min* Tutorial shows the Minimum amount of code required to implement a Scenario
* The *full* Tutorial shows how to implement a variety of different features of tfaip