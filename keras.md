# Running Tensorflow and Keras

* [Installation](#installation)
* [Using Keras](#using_Keras)
* [Common Problems](#common-problems)
On discovery cluster, you can use GPU with tensorflow or keras (tensorflow backend). To use either package, you need to install tensorflow-gpu. Currently, we are not able to use GPU with theano on discovery cluster.

## Installation

You should first load the Anaconda module, with the version you want to use. You can see available Anaconda modules by typing:
```
module avail
```
You can load Anaconda2/2.7 by typing:
```
module load anaconda2/2.7
```
For anaconda module to be loaded automatically everytime you login to the cluster, add this command, along with the following one to your [bashrc](Bashrc-spark-localmode) file:
```
export PATH="$HOME/anaconda2/2.7/bin:$PATH"
```

We advise you to install packages mentioned below in an environment (i.e. a separate directory for a specific set of packages). By doing so, if you make further installations and updates in future, previous versions will be easier to recover. To create an environment, please type:
```
conda create --name myenv python=2.7
```
by replacing `myenv` with the environment name you desire. After the installation completes, type
```
source activate myenv
```
to activate the environment you created and install the following packages into this environment. For this environment to automatically activate everytime you login to the cluster, add this command to your [bashrc](Bashrc-spark-localmode) file.

You can only install packages on gateways, so make sure you are not connected to a compute node before installation (but please remember not to run jobs on the gateways!!!). You need to load cuda before you start installing tensorflow and keras as follows:
```
module load cuda/9.2
```

Then, you can install tensorflow-gpu by typing:
```
pip install tensorflow-gpu
```
This takes care of installing tensorflow-gpu, keras-gpu, as well as other dependent packages.
You can use `conda install` to install other packages that you need. For example, you can install [scikit-learn](http://scikit-learn.org/stable/install.html) by typing `conda install scikit-learn`.

To verify you can run jobs on GPU, please reserve and log in to a GPU node (gpu), and type the following command:
```python
python
import tensorflow as tf
```
Make sure you do not observe an error before you move on.

## Using Keras
To test if the installation went correctly, please run the following test code. First, reserve a compute node as described [here](https://github.com/neu-spiral/Discovery-Cluster/wiki/interactive-mode). After you connect to the compute node, type:
```
python
```
to launch the python interpreter. Then, run the following test file:
```python
from tensorflow import keras
print(keras.__version__)
```
The output should be something like:
```
2.1.4-tf
```

If you are using Keras for the first time, [this tutorial](http://adventuresinmachinelearning.com/keras-tutorial-cnn-11-lines/) implements and tests a simple neural network and may be a good reference for starters.

If you want to run your keras model over multiple cores, you can submit your job in [batch mode](https://github.com/neu-spiral/Discovery-Cluster/wiki/batch-mode) and specify the number of cores as explained there.

##  Common Problems 

###   The NVIDIA driver on the cluster is incompatible with the module CUDA9.2 or CUDA9.0
We assume that you know how to allocate GPUs and run a task via slurm. If not please refer to this [tutorial](https://docs.google.com/presentation/d/1aKZzL3o5kf_RVm23YTuOLj1LI2DZFlzitA2g9w6axas/edit#slide=id.g412dc120e5_0_35) first.

**Reason for Incompatibility**: 
When we create our own working virtual environment via conda, the default tensorflow version evolves from time to time. Furthermore, new version always comes with own dependencies for example, tf 1.13 favors CUDA10. Conda will automatically install these dependencies in virtual environment including CUDA. To find this, you can ran command, `conda list` and will find `cudatoolkit 10` which overrides the module provided on cluster. 

**Solution**:
Current NVIDIA driver on cluster can only support up to CUDA9.2. So accordingly, when you install tensorflow, specify the version under 1.13 which is 
`conda install tensorflow-gpu=1.12`


