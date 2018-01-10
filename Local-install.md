# Prerequisites
1. Python 3.5

# Installation

1. clone this repo to your working directory
```bash
$ git clone https://github.com/neptune-ml/kaggle-toxic-starter.git
```

2. create [virtualenv](https://virtualenv.pypa.io/en/stable/) <a name="virtualenv"></a> with python 3.5
```bash
$ virtualenv toxic_venv -p python3.5
```

3. activate newly created virtualenv
```bash
$ source toxic_venv/bin/activate
```

4. install TensorFlow and Keras.
    - in case you **have GPU**
    ```bash
    $ pip3 install tensorflow-gpu==1.1.0
    $ pip3 install Keras==2.0.8
    ```
    - in case you **do not have GPU**
    ```bash
    $ pip3 install tensorflow==1.1.0
    $ pip3 install Keras==2.0.8
    ```

5. install remaining requirements
```bash
$ pip3 install -r requirements.txt
```
Note that neptune is included in the requirements.

6. register on the [neptune site](https://neptune.ml/ 'machine learning lab') to receive $100 in GPU time.

7. log in to [neptune](https://neptune.ml/ 'machine learning lab') via command line
```bash
$ neptune login
```

8. create neptune project
    * go to the [neptune](https://neptune.ml/ 'machine learning lab') site and log in
    * create new project named `toxic`. To do it follow the link `Projects` (top bar, left side), then click `New project` button. This action will generate project-key `TOX`, which is already listed in the `neptune_config.yaml`.

9. run first experiment
```bash
$ neptune run experiment_manager.py -- train_evaluate_predict_pipeline --pipeline_name glove_lstm
```