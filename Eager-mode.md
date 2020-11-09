Tensorflow 2 supports the eager execution of a graph. This simplifies/enables debugging of a model while it is running!

## Enable during training
Enable Eager mode during training `--trainer_params force_eager=True`.
Moreover, it can be useful to debug the graph creation. Since tf2_aip uses the Functional API of Tensorflow this is non trivial, but there is a workaround by setting `--scenario_params debug_graph_construction` which will create the training graph also in "Object" mode (can not be used as default, since exporting different graphs is not possible).

## Enable during LAV
In LAV, you must assure that the graph is *rebuilt* instead of loading it as a pure graph that can not run in eager mode. Do the following:
* Enable eager mode in LAV: `--lav_params run_eagerly=True`
* Allow to instantiate your model: Implement `ModeBase._get_additional_layers` and all custom (top-most) layers that are used by your model. If you use `GraphBase`, you only have to return your `GraphBase` implementation.