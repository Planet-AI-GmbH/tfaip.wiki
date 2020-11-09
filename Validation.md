# Validation
Validation during training is used to compute and print the validation performance and to compute the best performing model (see also [here](https://github.com/Planet-AI-GmbH/tf2_aip_base/wiki/Scenario-setup#user-content-model-py) for setup).

To specify a validation list use the `validation_list` parameter of `--data_params`.

## LAV during training
It is possible to run LAV  during training, i.e. loading the current model in a LAV-like scenario. To setup use `--trainer_params lav_every_n` parameter to specify on which epochs to run (first and last always), e.g. `--trainer_params lav_every_n 1` to run every epoch.
Specify the lists for LAV with `--data_params lav_lists`. By default the `validation_list` is used for `lav_lists`.
LAV will evaluate all metrics and print them (also to the tensorboard)

Note: LAV and validation on the same list will behave differently since the validation model is equivalent to the training graph while the LAV graph may differ (e.g. in S2S or Transformer).