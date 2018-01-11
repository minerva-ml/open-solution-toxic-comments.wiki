# Prerequisites
1. Installation was performed successfully. Refer to the [Getting started: Neptune Cloud](https://github.com/neptune-ml/kaggle-toxic-starter/wiki/Getting-started:-Neptune-Cloud) (preferred) or [Getting started: local instance](https://github.com/neptune-ml/kaggle-toxic-starter/wiki/Getting-started:-local-instance).
2. You are logged in to neptune
```bash
$ neptune login
```
3. In case you work locally (not is Neptune cloud) your virtualenv is activated.
```bash
$ source path/to/venv/toxic_venv/bin/activate
```

# First experiment
## Neptune cloud
```bash
$ neptune send experiment_manager.py --environment keras-2.0-gpu-py3 --worker gcp-gpu-medium --config neptune_config.yaml -- train_evaluate_predict_pipeline --pipeline_name glove_lstm
```
Note that data is already in the cloud and `neptune_config.yaml` is already filled with appropriate directories.

## Locally
1. Download data to the directory defined in `neptune_config.yaml#L29`. It is `data_dir`
2. Run function that will perform train/validation split for you:
```bash
$ cd path/to/toxic-starter
$ python experiment_manager.py train_valid_split --validation_size 0.2
```
3. Start experiment
```bash
$ neptune run experiment_manager.py -- train_evaluate_predict_pipeline --pipeline_name glove_lstm
```
