```
$ bazel build --config=opt --config=cuda //tensorflow/tools/pip_package:build_pip_package  

...

WARNING: /home/brook/.cache/bazel/_bazel_brook/da7749de660ec7f1f564ed581e24048c/external/protobuf_archive/WORKSPACE:1: Workspace name in /home/brook/.cache/bazel/_bazel_brook/da7749de660ec7f1f564ed581e24048c/external/protobuf_archive/WORKSPACE (@com_google_protobuf) does not match the name given in the repository's definition (@protobuf_archive); this will cause a build error in future versions
WARNING: /home/brook/.cache/bazel/_bazel_brook/da7749de660ec7f1f564ed581e24048c/external/grpc/WORKSPACE:1: Workspace name in /home/brook/.cache/bazel/_bazel_brook/da7749de660ec7f1f564ed581e24048c/external/grpc/WORKSPACE (@com_github_grpc_grpc) does not match the name given in the repository's definition (@grpc); this will cause a build error in future versions
WARNING: /home/brook/tensorflow/tensorflow/core/BUILD:1865:1: in includes attribute of cc_library rule //tensorflow/core:framework_headers_lib: '../../external/nsync/public' resolves to 'external/nsync/public' not below the relative path of its package 'tensorflow/core'. This will be an error in the future. Since this rule was created by the macro 'cc_header_only_library', the error might have been caused by the macro implementation in /home/brook/tensorflow/tensorflow/tensorflow.bzl:1163:30
WARNING: /home/brook/tensorflow/tensorflow/core/BUILD:1865:1: in includes attribute of cc_library rule //tensorflow/core:framework_headers_lib: '../../external/nsync/public' resolves to 'external/nsync/public' not below the relative path of its package 'tensorflow/core'. This will be an error in the future. Since this rule was created by the macro 'cc_header_only_library', the error might have been caused by the macro implementation in /home/brook/tensorflow/tensorflow/tensorflow.bzl:1163:30
WARNING: /home/brook/tensorflow/tensorflow/contrib/learn/BUILD:15:1: in py_library rule //tensorflow/contrib/learn:learn: target '//tensorflow/contrib/learn:learn' depends on deprecated target '//tensorflow/contrib/session_bundle:exporter': No longer supported. Switch to SavedModel immediately.
WARNING: /home/brook/tensorflow/tensorflow/contrib/learn/BUILD:15:1: in py_library rule //tensorflow/contrib/learn:learn: target '//tensorflow/contrib/learn:learn' depends on deprecated target '//tensorflow/contrib/session_bundle:gc': No longer supported. Switch to SavedModel immediately.
```
--- 

```
$ bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_pkg

...

Sat Feb 24 20:47:15 UTC 2018 : === Using tmpdir: /tmp/tmp.UPH9HYQncs
~/tensorflow/bazel-bin/tensorflow/tools/pip_package/build_pip_package.runfiles ~/tensorflow
~/tensorflow
/tmp/tmp.UPH9HYQncs ~/tensorflow
Sat Feb 24 20:47:16 UTC 2018 : === Building wheel
warning: no files found matching '*.dll' under directory '*'
warning: no files found matching '*.lib' under directory '*'
warning: no files found matching '*.h' under directory 'tensorflow/include/tensorflow'
warning: no files found matching '*' under directory 'tensorflow/include/Eigen'
warning: no files found matching '*' under directory 'tensorflow/include/external'
warning: no files found matching '*.h' under directory 'tensorflow/include/google'
warning: no files found matching '*' under directory 'tensorflow/include/third_party'
warning: no files found matching '*' under directory 'tensorflow/include/unsupported'

```

---

```
$ pip install /tmp/tensorflow_pkg/tensorflow-1.6.0rc1-cp36-cp36m-linux_x86_64.whl 
tensorflow-1.6.0rc1-cp36-cp36m-linux_x86_64.whl is not a supported wheel on this platform.

$ . ~/.bashrc
$ pip install /tmp/tensorflow_pkg/tensorflow-1.6.0rc1-cp36-cp36m-linux_x86_64.whl 
Processing /tmp/tensorflow_pkg/tensorflow-1.6.0rc1-cp36-cp36m-linux_x86_64.whl

...

Successfully installed ...
```