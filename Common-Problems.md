# Common Problems 
Here are some common problems when using cluster 
* [Tensorflow and Keras related](#tensorflow-keras)

## Tensorflow Keras 
###  CUDA driver version is insufficient for CUDA runtime version
We assume that you know how to allocate gpu and run a task. If not please refer to this [tutorial](https://docs.google.com/presentation/d/1aKZzL3o5kf_RVm23YTuOLj1LI2DZFlzitA2g9w6axas/edit#slide=id.g412dc120e5_0_35) first.

After loading the module CUDA9.2 or CUDA9.0, NVIDIA driver on cluster suppose to be compatible. Why driver insufficient? 

**Reason**: 
When we create our own working virtual environment via conda, the default tensorflow version evolves from time to time. Furthermore, new version always comes with own dependencies for example, tf 1.13 favors CUDA10. Conda will automatically install these dependencies in virtual environment including CUDA. To find this, you can ran command, `conda list` and will find `cudatoolkit 10` which overrides the module provided on cluster. 

**Solution**:
Current NVIDIA driver on cluster can only support up to CUDA9.2. So accordingly, when you install tensorflow, specify the version under 1.13 which is 
`conda install tensorflow-gpu=1.12`


