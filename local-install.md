This project assumes python 3.5.
1. clone this repo
```bash
$ git clone https://github.com/neptune-ml/kaggle-toxic-starter.git
```
2. install TensorFlow and Keras.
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
3. install remaining requirements
```bash
$ pip3 install -r requirements.txt
```
4. register on the [neptune site](https://neptune.ml/ 'machine learning lab') to receive $100 in GPU time.
5. log in to [neptune](https://neptune.ml/ 'machine learning lab') via command line
```bash
$ neptune login
```
6. Create new project named `toxic` it will generate project-key TOX for you

7. run first experiment
```bash
$ neptune run experiment_manager.py -- train_evaluate_predict_pipeline --pipeline_name glove_lstm
```