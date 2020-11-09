## tfaip-experimenter

The experimenter script (`tfaip-experimenter`) is one option to configure and skedule multiple experiments using an excel sheet.
The [sample xlsx](https://github.com/Planet-AI-GmbH/tf2_aip_base/raw/branch/devel/tfaip/scripts/xlsxexperimenter/example.xlsx) file shows how to define parameters:

* The first row defines the "location" of the "COMMAND", "SCENARIO", "ID", and "PARAMS"
* the second row of the parameters "PARAMS" are the `--parameter_group`
* the thrid row of the parameters are the actual parameters (e.g., epochs)

Each of the following rows is one experiment.

### GPU selection
* `--gpus 0 1 2`: will use the gpu 0 1 2 and skedule one job per gpu
* `--gpus 0a 0b 1a`: will skedule two jobs on gpu 0 (`TS_SOCKED=gpu0a/gpu0b`) and one on gpu 1a.

Skeduling is performed by `tsp`:
* read output using `TS_SOCKED=gpu0 tsp -c`
* Note: always be in the same directory if you start a script since the sockes will be created in the current working dir

### Monitor script
To monitor the experiments use e.g. the following script (and of course tensorboard)

```sh
#!/usr/bin/env sh

tmux start-server

# create a session with five panes
tmux new-session -d -s Monitor -n Shell1 -d "TS_SOCKET=gpu0 tsp -c"
tmux split-window -t Monitor:0 "TS_SOCKET=gpu1 tsp -c"
tmux split-window -t Monitor:0 "TS_SOCKET=gpu2 tsp -c"
tmux select-layout -t Monitor:0 tiled
tmux split-window -t Monitor:0 "TS_SOCKET=gpu3 tsp -c"
tmux split-window -t Monitor:0 "watch -n5 nvidia-smi"
tmux split-window -t Monitor:0 "htop"

# change layout to tiled
tmux select-layout -t Monitor:0 tiled


tmux attach -t Monitor

```