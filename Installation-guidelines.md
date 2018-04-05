## Install CUDA (only if GPU available)

- download cuda 9.0: https://developer.nvidia.com/cuda-90-download-archive
- download cudnn for cuda 9.0 [v.7.11] - Linux version
- run file `.run`
- update `.bashrc`
  ```
  export CUDA_HOME=/usr/local/cuda-9.0
  export PATH=$CUDA_HOME/bin:$CUDA_HOME/extras/CUPTI/include:$PATH
  export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$CUDA_HOME/extras/CUPTI/lib64
  ```
- move include + lib64 libraires to `$CUDA_HOME/include/bin` and `$CUDA_HOME/lib64`

## Install Keras + TensorFlow in virtual environment with `conda`

#### Create environment with conda
   
```
conda  create --name “name_of_environment” pip python=3.4
```
(It also works with other versions of python (3.4, 3.5, 3.6))   

#### Activate environment
    
```
source activate <name_of_environment>
```

#### Install Tensorflow

```
pip install --ignore-installed --upgrade <tf_binary_url>
```


`<tf_binary_url>` is one of the following, depending on the python version installed:

- (Python 2.7): https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow_gpu-1.6.0-cp27-none-linux_x86_64.whl
- (Python 3.4) : https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow_gpu-1.6.0-cp34-cp34m-linux_x86_64.whl
- (Python 3.5) : https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow_gpu-1.6.0-cp35-cp35m-linux_x86_64.whl
- (Python 3.6) : https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow_gpu-1.6.0-cp36-cp36m-linux_x86_64.whl

#### Install keras
```
conda install -c anaconda keras-gpu
```
