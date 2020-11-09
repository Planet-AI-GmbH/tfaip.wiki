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

### scenario.py
Each scenario requires the implementation of `ScenarioBase`.
The implemenation of `Scenario.__init__`, `Scenario.create_data`, or `Scenario.create_model` is typically used to setup or share parameters between the model and the data (e.g. number of classes, ...). The `Scenario` requires at least the definition of `get_params_cls`, `model_cls`, and `data_cls`:

Custom implementation including custom parameters:
```python
class Scenario(ScenarioBase):
    @classmethod
    def model_cls(cls) -> Type['ModelBase']:
        return TutorialModel

    @classmethod
    def data_cls(cls) -> Type['DataBase']:
        return Data
        
    @staticmethod
    def get_params_cls() -> Type[ScenarioBaseParams]:
        return ScenarioParams

    def __init__(self, params: ScenarioParams):
        super().__init__(params)
```

#### ScenarioParams (optional)
To add global parameters to the scenario, i.e. parameters that not required in the data nor in the model you can extend `ScenarioBaseParams` and specify `Scenario::get_params_cls()`.

```python
@dataclass_json
@dataclass
class ScenarioParams(ScenarioBaseParams):
    pass

```

### data.py
The data file is used to extend the `DataBaseParams` and define the input data pipelines for the model by extending `DataBase`.
You must implement the methods `_get_train_data`, `_get_val_data` which are expected to return a `tf.data.Dataset` and `_input_layer_specs` and `_target_layer_specs` which must return the `TensorSpecs` of all outputs.
The data class works with dictionaries as input and target.

Note:
* The data implementation class must be added to the `Scenario` class
* A custom `DataParams` class must be added to the `Data` implementation
* Work with dictionaries
* The output dictionay keys are the names for data input in the `frozen` graph (e.g. when calling the model in java)

Example to load and pipe data from 'fashion_mnist` or `mnist` (tensorflow tutorial):
```python
from dataclasses import dataclass
import logging
import tensorflow as tf
import tensorflow.keras as keras
from dataclasses_json import dataclass_json

from tfaip.base.data.data import DataBaseParams, DataBase

logger = logging.getLogger(__name__)


@dataclass_json
@dataclass
class DataParams(DataBaseParams):
    dataset: str = 'fashion_mnist'


class Data(DataBase):
    @staticmethod
    def get_params_cls():
        return DataParams

    def __init__(self, params: DataParams):
        super().__init__(params)
        self._params = params

        # This tutorial is not based on lists, so just set them as dummy since the values are checked for non empty
        self._params.train_lists = ['NOT_REQUIRED']
        self._params.val_list = 'NOT_REQUIRED'

        dataset = getattr(keras.datasets, self._params.dataset)
        self._train, self._test = dataset.load_data()

    def _get_train_data(self):
        def group(img, gt):
            return {'img': img}, {'gt': gt}
        return tf.data.Dataset.from_tensor_slices(self._train).batch(self._params.train_batch_size).repeat().map(group)

    def _get_val_data(self):
        def group(img, gt):
            return {'img': img}, {'gt': gt}
        return tf.data.Dataset.from_tensor_slices(self._test).batch(self._params.val_batch_size).map(group)

    def _input_layer_specs(self):
        return {'img': tf.TensorSpec(shape=(28, 28), dtype='int32')}

    def _target_layer_specs(self):
        return {'gt': tf.TensorSpec(shape=[], dtype='int32')}

```

### model.py
The model defines the actual graph of the neural network. Extend `ModelBaseParams` to add custom model parameters, and add it to the `Model` implementation.

Functions to override:
* Implement `_build` to construct the graph. The output is a dictionary whose keys are the keys to export (e.g., the keys are used when accessing the model in java). It is most convinient to define an additional `GraphBase` class which handles the actual construction of the model. (See `_get_additional_layers`)
* Implement `_loss` (return a dict of losses), as this is required for training, multiple losses are allowed (`_loss_weigths` to weight the loss)
* Implement `_metric` (return a dict of `SimpleMetric`) to define metrics to be evaluated during training and validation (including LAV). `SimpleMetric` is a `NamedTuple` of `(target, output, keras.Metric)` (`target` and `output` are `str` of the respective directories.
* (Optionally/Alternatively) Implement `_extended_metric` and return a dictionary of `tf.Tensors` (scalar valued) which will be treated as metric as well. `_extended_metric` allows to use multiple `inputs`, `outputs` and `targets` to define one metric. `SimpleMetric` only allows for one `target` and `output` (and a `_sample_weights`)
* `_sample_weights -> Dict[str, tf.Tensor]` (optional): return a dict of `key`=loss or metric name (same key as in `_metric` or `_extended_metric`) and return the weight of the batch based on the `inputs` and `outputs` of the model.
* `_loss_weights -> Dict[str, float]` (optional): same as `_sample_weights` but for multiple loss implementations (`_loss`)
* `_get_additional_layers` (optional) return all possible top-most layers (e.g. all `GraphBase`s of this model) to allow eager execution during LAV (`--lav_params run_eagerly=True` is also required)
* `_best_logging_settings`: return `mode, metric` to allow the trainer to determine the current best model on the validation data.
* `_target_prediction` (optional): return the `final output of the model` and the `final prediction`. This output can be dumped as `prediction` and `target` during LAV for further analysis. E.G. in the `ATR` case this method returns the target string and the decoded output string
* `_print_evaluate` (optioanl, recommended): use `print_fn` to print the current `performance` of the model. (e.g., print `_target_prediction`, which is the default)

An example implementation for Fashion MNIST and two different graphs (`MLP` or `Conv`):
```python
from dataclasses import dataclass
from dataclasses_json import dataclass_json
from typing import Dict, Any, List, Type
import tensorflow as tf
import tensorflow.keras as keras
import tensorflow.keras.backend as K

from tfaip.base.model import ModelBaseParams, ModelBase
from tfaip.base.model import GraphBase
from tfaip.base.model.components.ff_layer import FF
from tfaip.base.model.modelbase import SimpleMetric
from tfaip.util.typing import AnyNumpy


@dataclass_json
@dataclass
class ModelParams(ModelBaseParams):
    n_classes: int = 10


class TutorialModel(ModelBase):
    @staticmethod
    def get_params_cls():
        return ModelParams

    @staticmethod
    def _get_additional_layers() -> List[Type[keras.layers.Layer]]:
        return [MLPLayers]

    def __init__(self, params: ModelParams, *args, **kwargs):
        super(TutorialModel, self).__init__(params, *args, **kwargs)
        self._params: ModelParams = self._params  # For IntelliSense
        self.model = MLPLayers(self._params)
        self.predict_layer = keras.layers.Lambda(lambda x: K.softmax(x), name='pred')
        self.class_layer = keras.layers.Lambda(lambda x: K.argmax(x), name='class')

    def _best_logging_settings(self):
        return "max", "acc"

    def _loss(self, inputs, outputs) -> Dict[str, tf.Tensor]:
        return {'loss': tf.keras.layers.Lambda(
            lambda x: tf.keras.metrics.sparse_categorical_crossentropy(*x, from_logits=True), name='loss')(
            (inputs['gt'], outputs['logits']))}

    def _extended_metric(self, inputs, outputs) -> Dict[str, tf.keras.layers.Layer]:
        return {'acc': tf.keras.layers.Lambda(lambda x: tf.keras.metrics.sparse_categorical_accuracy(*x), name='acc')(
            (inputs['gt'], outputs['pred']))}

    def _metric(self):
        return {'simple_acc': SimpleMetric("gt", "class", keras.metrics.Accuracy())}

    def _build(self, inputs: Dict[str, Any]) -> Dict[str, Any]:
        logits = self.model(K.expand_dims(K.cast(inputs['img'], dtype='float32') / 255, -1))
        pred = self.predict_layer(logits)
        cls = self.class_layer(pred)
        return {'pred': pred, 'logits': logits, 'class': cls}

    def _print_evaluate(self, inputs, outputs: Dict[str, AnyNumpy], targets: Dict[str, AnyNumpy], data, print_fn=print):
        correct = outputs['class'] == targets['gt']
        print_fn(f"PRED/GT: {outputs['class']}{'==' if correct else '!='}{targets['gt']} (p = {outputs['pred'][outputs['class']]})")


class MLPLayers(GraphBase):
    @classmethod
    def params_cls(cls):
        return ModelParams

    def __init__(self, params: ModelParams):
        super(MLPLayers, self).__init__(name)
        self.n_classes = params.n_classes
        self.flatten = keras.layers.Flatten()
        self.ff = FF(out_dimension=128, name='f_ff', activation='relu')
        self.logits = FF(out_dimension=n_classes, activation=None, name='classify')

    def call(self, images, **kwargs):
        return self.logits(self.ff(self.flatten(images), **kwargs), **kwargs)

```