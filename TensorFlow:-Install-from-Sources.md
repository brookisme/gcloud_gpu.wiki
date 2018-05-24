[Installing tensorflow from sources](https://www.tensorflow.org/install/install_sources) can things up quite a bit. This is especially true for CPU installs. It also gets rid of pesky warnings.

##### INSTALL BAZEL https://docs.bazel.build/versions/master/install-ubuntu.html
```bash
# jdk
sudo apt-get install openjdk-8-jdk
# setup
echo "deb [arch=amd64] http://storage.googleapis.com/bazel-apt stable jdk1.8" | sudo tee /etc/apt/sources.list.d/bazel.list
curl https://bazel.build/bazel-release.pub.gpg | sudo apt-key add -
# bazel
sudo apt-get update && sudo apt-get install bazel
sudo apt-get upgrade bazel
```
---
##### TENSORFLOW SETUP

```bash
git clone https://github.com/tensorflow/tensorflow 
cd tensorflow
git checkout Branch # where Branch is the desired branch
```

```bash
#
# GPU ONLY
#
sudo apt-get install libcupti-dev 
```

```bash
# if gpu install:
#   - select y for GPU support 
#   - for cuda location use /usr/local/cuda-9.1
# use defaults for the rest (especially for march native question)

./configure 
```

---
##### TENSORFLOW BUILD

###### bazil build: this takes a long time >30 mins
```bash
# CPU
bazel build --config=opt //tensorflow/tools/pip_package:build_pip_package

# GPU
bazel build --config=opt --config=cuda //tensorflow/tools/pip_package:build_pip_package 
```

###### build package
```bash
# build package
bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_pkg
```

###### install
```bash
# - do not use "sudo" as in instructions
# pip install --ignore-installed/tmp/tensorflow_pkg/tensorflow-X.Y.Z-py2-none-any.whl
# - get XYZ by "tabbing" /tmp/tensorflow_pkg/ directory ...
pip install --ignore-installed/tmp/tensorflow_pkg/
```

---
##### TEST INSTALL
```bash
# must not be in tensorflow directory
cd ~ 
# test
python -c "import tensorflow as tf;print(tf.Session().run(tf.constant('Hi TF')))"
```
