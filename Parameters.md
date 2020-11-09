# Parameter classes
The parameter classes of each component of `tfaip` is wrapped by a `dataclass` and `dataclass_json`. This allows to easily extend, load, and store the settings of a scenario, training, ... Furthermore, the parameter classes are used to automatically generate the `argparse` parameters.

In the following all primary parameter classes are listed
* `TrainerParams`
    * `DeviceParams`
    * `OptimizerParams`
    * `LearningRateParams`
    * `WarmstartParams`
* `LAVParams`
* `ScenarioBaseParams`
    * `DataBaseParams`
    * `ModelParams`


## Parameters
All parameters that shall be available during training or loading of a model (e.g. resume training, or LAV) must be added to a params class within the hierarchy (see above). 

### Parameter subclasses
You are allowed to add additional parameter classes. Make sure to use a descriptive name since the hierarchie is flattened in the argparser.

### Hidden parameters
Parameters that end with and underscore `_` will not be added to argparse. These parameters are considered to be *state* parameters that are set or changed during training (e.g., `TrainerParams::export_best_state_`) or are set by the scenario to exchange information (e.g., the `DataParams` define `num_classes` which are passes to `ModelParams::num_classes_` during the setup of the scenario). 

## Argparse (automatic parameters)
The parameter hierarchy is parsed and flattened to allow to set the parameters from the command line. The following types are supported:
* Primitive types: `str`, `int`, `float`, `bool`
* Enums: `IntEnum`, `Enum` with `str`
* Lists: `List[str]`, `List[int]`, `List[float]`, `List[Enum]`
* Other dataclasses defined with `@dataclass`

Naming convention:
* Dataclasses are added as root parameter, e.g. `--model_params` or `--trainer_params`
* sub-parameters are set via `key=value`.
* Lists are separated by `,` and optionally surrounded by `[]`. Spaces must be escaped (or just dont use), e.g. `--data_params train_lists=list1,list2,list3`
* Note: Parameters that end with an underscore `_` are ignored (see Hidden Parameters)

Help string:
* To add a help string to the parameters that is displayed in the command line use:

```python
from dataclasses import dataclass, field
from typing import List


@dataclass
class ExampleParams:
    example: TYPE = field(default=DEFAULT_VALUE, metadata=dc_meta(help="HELP STR"))
    
    # For example
    epochs: int = field(default=1000, metadata=dc_meta(help="Number of epochs to train"))
    # Or with factory
    gpus: List[int] = field(default_factory=list, metadata=dc_meta(help="GPUs to use"))
```