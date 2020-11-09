To load an validate a model use a [saved model](https://github.com/Planet-AI-GmbH/tf2_aip_base/wiki/Model-exporting) (e.g. export or best) and the `tfaip-lav` script, usage:

```
tfaip-lav --export_dir PATH_TO_SAVED_MODEL
```

### Parameters (custom val list)
This will run LAV on the `lav_lists` param of the model, you can adapt the list by overwriting the list:
```
--data_params lav_lists=OTHER_VAL_LIST
```
Use `val_batch_size`, `val_num_processes`, ... for further options.

### Other parameters
* `--run-eagerly` run lav in eager mode (for debugging, note, your model must implement [`_get_additional_layers`](https://github.com/Planet-AI-GmbH/tf2_aip_base/wiki/Model-exporting))
* `--dump` dumps the targets and predictions to a pickle file (see [`_target_prediction`](https://github.com/Planet-AI-GmbH/tf2_aip_base/wiki/Model-exporting))

### External tfaip usage
If you want to LAV an externally defined model, use a script similar to [training](https://github.com/Planet-AI-GmbH/tf2_aip_base/wiki/Training#user-content-external):
```python
import os
from tfaip.scripts.lav import run
from tfaip.scenario import load_all_scenarios, scenarios

this_dir = os.path.dirname(os.path.realpath(__file__))

# register custom scenarios
# scenarios()  # call this if the tfaip scenarios shall be available to your script
load_all_scenarios(os.path.join(this_dir, relative_path_to_scenario_base_package), 'BASE_PACKAGE_OF_THE_SCENARIO')

# run the lav script
run()

```