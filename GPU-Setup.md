

First check that CUDA is installed correctly:
```
nvidia-smi
```

After signing up you can download cudnn from here [https://developer.nvidia.com/rdp/cudnn-download](https://developer.nvidia.com/rdp/cudnn-download). I've saved a version to cloud-storage, which makes copying to a compute instance lightning fast.


```bash
# download cudnn v7
# wget https://storage.googleapis.com/bgw-public/cudnn/9.2/cudnn-9.2-linux-x64-v7.1.tgz
wget https://storage.googleapis.com/bgw-public/cudnn/9.1/cudnn-9.1-linux-x64-v7.tgz

# unpack
#tar zxvf cudnn-9.2-linux-x64-v7.1.tgz 
tar zxvf cudnn-9.1-linux-x64-v7.tgz

# move cuda to usr/local
sudo mv cuda/lib64/* /usr/local/cuda-9.1/lib64/
sudo mv cuda/include/* /usr/local/cuda-9.1/include/

# soft link /usr/local/cuda-9.1 to /usr/local/cuda
sudo ln -s /usr/local/cuda-9.1 /usr/local/cuda

# install samples
cuda-install-samples-9.1.sh  ~ 

# check cuda install
pushd NVIDIA_CUDA-9.1_Samples/1_Utilities/deviceQuery
make
./deviceQuery 
popd
```
