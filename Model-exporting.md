During training several models/weights are logged:

* `checkpoint`: stores the complete state (weights and optimizer). used to [resume the training](https://github.com/Planet-AI-GmbH/tf2_aip_base/wiki/Training#user-content-resume-training)
* `best`: saved model, that stores the best model on the validation set
* `export`: saved model, the final state of the model

There are three formats:
* checkpoint: only the weights are stored. Can only be used to continue the training or for [warmstart](https://github.com/Planet-AI-GmbH/tf2_aip_base/wiki/Warmstarting)
* saved model (serving): the model and the weights are stored. Can be used in LAV and from other apis (e.g., java). Can also be used for [warmstart](https://github.com/Planet-AI-GmbH/tf2_aip_base/wiki/Warmstarting)
* frozen model (frozen): the model and the weights are stored. Can be used from other apis (e.g., java)

## Customizing the exported model
By default all inputs (`DataSet.input_specs()`) and all outputs (of `ModelBase._build`) are used to construct the prediction model. This behavior can be overwritten be implementing `ModelBase._export_graphs` which expects you to return a `List[ExportGraph]`. Each graph can vary the inputs and outputs of the model or even add new `keras.layer.Input` and recall `Mode._build` since weights are automatically shared.
