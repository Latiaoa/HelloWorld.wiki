# 计划

1.跑通hiptestsuit。
* 已经修改权限，可以往 usr/local/include install Googletest。
* 新的问题
>``` /usr/bin/env: python3: No such file or directory
>   Linking CXX executable hip_test
>   /usr/bin/env: python3: No such file or directory
>   /opt/rh/devtoolset-7/root/usr/lib/gcc/x86_64-redhat-linux/7/../../../../bin/ld: cannot find -lgtest
>```
找不到/usr/bin/env;找不到 -lgtest。
>2.```/public/software/compiler/rocm/rocm-3.9.1/include/hip/hip_common.h:30:9: warning: '__HIP_PLATFORM_HCC__' macro redefined [-Wmacro-redefined]
>#define __HIP_PLATFORM_HCC__
>        ^
><command line\>:3:9: note: previous definition is here```
*