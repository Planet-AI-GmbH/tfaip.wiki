Steps to convert a scenario (e.g. from TF1 AIP, tf_neiss) to a TF2 AIP scenario

## Preliminary remarks
* other frameworks (in contrast to tf2_aip) may group by "component" (input/model/trainer/...) instead of "scenario"
* or require a trainer/lav for every scenario, this is obsolet in tf2_aip
* Write [tests](https://github.com/Planet-AI-GmbH/tf2_aip_base/wiki/Tests) to test your scenario. Write also a test to test your data pipeline

## Convert
### Setup
[Setup](https://github.com/Planet-AI-GmbH/tf2_aip_base/wiki/Scenario-setup) a new scenario

### Convert the data pipline
The data class is equivalent to the tf1aip input_fn.
* Add the desired parameters (command line arguments) to your new `DataParams` class and 
* copy the content of your `InputFnBase` (old: `get_input_fn_train`, ...) to `Data` (new: `_get_train_data`) which also expects a `tf.data.Dataset` as return value (so really just copy)
* Implement `_input_layer_specs` (former `Model.get_placeholder`) and `_target_layer_specs` to define the inputs and targets. Note the input names will be the names how to pass data to the model on the exported graph
* Optionally implement `dump_resources` if additional resources are required for the model on export


### Convert the Model and the Graph
This steps is the most complicated, since "actual" work is required.

The former `ModelBase` equates the `Model`:
* Move all required parameters to `ModelParams`
* `get_placeholder` is now part of `Data._input_layer_specs`
* `get_output_nodes` and `get_target_keys` is not required, just return a dict with the correct keys for the output nodes
* `get_hooks` is not available anymore
* `get_predictions` is now `_target_prediction`
* `export_helper` is now `dump_resources` (model will be saved automatically, no need to export the graph)
* `get_loss` is `_loss` and returns a dict of losses. Use `_loss_weights` to specify the weight of multiple losses
* `get_metrics` is `_metrics` (returns dict of `SimpleMetric`, which uses `keras.Metric`) or `_extended_metrics` (returns a dict of scalars)
* `set_tensorboard` was removed
* `print_evaluate` is `_print_evaluate`
* (Optional): Implement `_sample_weights` to weight metrics
* Implement `_build` to construct your graph (return all output nodes with correct key names)
* Implement `_best_logging_settings` to define which metric/loss to be used to compute to current best model

The former `Graph` equates a `GraphBase` (but can also be directly implemented in `Model`):
* Inherit your `Graph` from `GraphBase` and implement `params_cls()`
* Implement `GraphBase.call` to construct the actual graph
* (optional) Implement `Model._get_additional_layers(): return [Graph]` to allow eager execution during LAV (required for debugging)
* Best practice: Define all required layers in the constructor or `build()` and use those in the `call` function to build the actual graph


### Convert the trainer
* Simply remove the complete trainer class.
* Add all parameters to the respective data classes
* Optional: if you really need a custom implementation of training, write an issue, this should usually not be the case.

### Convert LAV
* Simply remove the complete LAV class
* All parameters should already be present in the model/data definitions (or in the global LAV)
* LAV in `tf2aip` will compute the results of all metrics of the model and print the output. Furthermore, overriding `Model._target_prediction` or `Model._print_evaluate` should be overridden to print the results.
* If you need custom callbacks, e.g. to store the results or plot anything, then [Override the LAV class](https://github.com/Planet-AI-GmbH/tf2_aip_base/wiki/Load-And-Validate-%28LAV%29)

### Write Tests
Please write tests to test your model (you can just copy an existing test and change the Scenario/Model to yours)

### Write Benchmarks
Optionally also write benchmarks to test the speed of your data pipeline or training iterations.
