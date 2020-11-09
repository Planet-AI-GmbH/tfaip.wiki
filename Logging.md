# Logging
`tfaip` uses the `logging` module of python.

## Setting the log level
TBD

## Writing to logs
Use the `logging` module of python, e.g. start of each file:
```python
import logging
logger = logging.getLogger(__name__)
```

Logging events written to `logger` will then be printed and also written to the `train.log` (during training).