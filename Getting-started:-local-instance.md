# Prerequisites
1. Python 3.5
2. [Neptune](https://neptune.ml/)

# Installation

clone this repo to your working directory
```bash
$ git clone https://github.com/neptune-ml/kaggle-toxic-starter.git
```

create [virtualenv](https://virtualenv.pypa.io/en/stable/) <a name="virtualenv"></a> with python 3.5
```bash
$ virtualenv toxic_venv -p python3.5
```

activate newly created virtualenv
```bash
$ source toxic_venv/bin/activate
```

install TensorFlow and Keras.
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

install remaining requirements (note that neptune is included in the requirements)
```bash
$ pip3 install -r requirements.txt
```

### [Neptune](https://neptune.ml/ 'machine learning lab') setup
- register on the [neptune site](https://neptune.ml/ 'machine learning lab') to receive $5 in GPU time.
- create neptune project
    * go to the [neptune](https://neptune.ml/ 'machine learning lab') site and log in
    * create new project named `toxic`. To do it follow the link `Projects` (top bar, left side), then click `New project` button. This action will generate project-key `TOX`, which is already listed in the `neptune_config.yaml`.

log in to [neptune](https://neptune.ml/ 'machine learning lab') via command line
```bash
$ neptune login
```

### Create train and validation split
- define paths in the neptune.yaml file 
```yaml
  data_dir: path/to/my/data/dir
```
- run train test splitting script
```bash
neptune run -- train_valid_split
```
**At this point you are ready to go! :-)**