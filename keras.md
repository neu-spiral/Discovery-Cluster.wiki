# Running Keras

* [Installation](#installation)
* [Using Keras](#using_Keras)

On discovery cluster, you can use GPU with [tensorflow](https://www.tensorflow.org/) or [keras](https://keras.io/) (tensorflow backend). To use either package, you need to install [tensorflow-gpu (version 1.0.1)](https://www.tensorflow.org/). Currently, we are not able to use GPU with [theano](http://deeplearning.net/software/theano/) on discovery cluster.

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

You need to install cudatoolkit (version 7.5) and cudnn (version 5.1) before you start installing tensorflow and keras.
```
conda install cudatoolkit=7.5
conda install cudnn=5.1
```

After cuda related packages finish installation, you can install tensorflow-gpu (version 1.0.1) and keras-gpu, please type:
```
conda install tensorflow-gpu=1.0.1
conda install numpy scipy
conda install scikit-learn
conda install pillow
conda install h5py
conda install keras-gpu
```
You can use `conda install` to install other packages that you need. For example, you can install [scikit-learn](http://scikit-learn.org/stable/install.html) by typing `conda install scikit-learn`. Note that you can only install packages on gateways. But please remember not to run jobs on the gateways!!!

To verify you can run jobs on GPU, please reserve and log in to a GPU node (par-gpu or par-gpu-2), and type the following command:
```
python
import tensorflow as tf
```
If you observed the following libraries are successfully opened, then you can running jobs using GPU.
```
I tensorflow/stream_executor/dso_loader.cc:135] successfully opened CUDA library libcublas.so.7.5 locally
I tensorflow/stream_executor/dso_loader.cc:135] successfully opened CUDA library libcudnn.so.5 locally
I tensorflow/stream_executor/dso_loader.cc:135] successfully opened CUDA library libcufft.so.7.5 locally
I tensorflow/stream_executor/dso_loader.cc:135] successfully opened CUDA library libcuda.so.1 locally
I tensorflow/stream_executor/dso_loader.cc:135] successfully opened CUDA library libcurand.so.7.5 locally
>>> 
``` 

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

If you want to run your keras model over multiple cores, you can submit your job in [batch mode](https://github.com/neu-spiral/Discovery-Cluster/wiki/batch-mode) and specify the number of cores as explained there.