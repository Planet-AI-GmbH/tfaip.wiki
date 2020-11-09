# Training
Training is started depending on your scenario setup (i.e. internal or external usage of tfaip).

## Basic usage
Training of an internal model (model that is defined in `tfaip/scenario`) can be performed by the `train.py` script. If `tfaip` is [installed]([warmstart](https://github.com/Planet-AI-GmbH/tf2_aip_base/wiki/Warmstarting), you can call `tfaip-train` (advantage: no `PYTHONPATH` must be set).

`tfaip-train` requires the scenario to run and the parameters:

```
tfaip-train {SCENARIO_NAME} PARAMS
```
The scenario name of subdirectories are separated by a `.` instead of `/`, e.g.
```
tfaip-train imageclassification.mnist ...
```

## Resume Training

Training can be resumed using `python resume_training.py` or `tfaip-resume-trainin`. Specify a checkpoint and thats it, e.g.:
```
tfaip-train tutorial --trainer_params checkpoint_dir=model_output
# CANCELLED
tfaip-resume-training model_output

```
Resume training and adapt parameters (e.g., extend the `epochs`): This is not supported directly, yet, however you can manipulate the `trainer_params` in the `checkpoint_dir` and manually adapt the settings
