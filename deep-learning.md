# Deep Learning Using Keras

* [Installation](#installation)
* [Using GPU](#using-gpu)

On discovery cluster, you can use GPU with [tensorflow](https://www.tensorflow.org/) or [keras](https://keras.io/) (tensorflow backend). To use either package, you need to install [tensorflow](https://www.tensorflow.org/). Currently, we are not able to use GPU with [theano](http://deeplearning.net/software/theano/) on discovery cluster.

## Installation

Please download linux version miniconda installer from [here](https://conda.io/miniconda.html), and upload the installer to discovery cluster.

Log in to discovery cluster, and change the current directory to the folder containing miniconda installer that you upload to.

To make the installer executable, type:
```
chmod +x Miniconda2-latest-Linux-x86_64.sh
```
You can install miniconda by typing:
```
./Miniconda2-latest-Linux-x86_64.sh
```
After installation of miniconda, you can use miniconda to install python packages. For example, to install tensorflow and keras, please type:
```
conda install tensorflow
conda install keras
```
You can use `conda install` to install the packages that you need. For example, you can install [scikit-learn](http://scikit-learn.org/stable/install.html) by typing `conda install scikit-learn`. Note that you can only install packages on gateways. But please remember not to run jobs on the gateways!!!

## Using Keras
First of all, you should set the backend of keras as tensorflow. Login to Discovery Cluster and open keras.json file by typing:
```
vim .keras/keras.json
```
To edit this file, press `i`. Then, set `"backend" = "tensorflow"`. You can find the details about other variables in this file [here](http://faroit.github.io/keras-docs/1.2.0/backend/#kerasjson-details).
To save and quit the json file: press Esc, type `:wq!` and press Enter.

To test if the installation went correctly, please run the following test code. First, reserve a compute node as described [here](https://github.com/neu-spiral/Discovery-Cluster/wiki/interactive-mode). After you connect to the compute node, type:
```
python
```
to launch the python interpreter. Then, run the following test file:
```
from keras import backend
print(backend._BACKEND)
```
The output should be:
```
tensorflow
```
If you are using Keras for the first time, [this tutorial](https://machinelearningmastery.com/tutorial-first-neural-network-python-keras/) implements and tests a simple neural network and may be a good reference for starters.

## Using GPU

If a [tensorflow](https://www.tensorflow.org/) operation has both CPU and GPU implementations, the GPU devices will be given priority.

If you are using [keras](https://keras.io/) with tensorflow backend, your code will automatically run on GPU if any available GPU is detected.