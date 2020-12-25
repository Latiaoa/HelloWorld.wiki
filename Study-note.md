# 计划

1.跑通hiptestsuit。
* 已经修改权限，可以往 usr/local/include install Googletest。
* 新的问题
> `/usr/bin/env: python3: No such file or directory`  
找不到env文件夹  
> `/opt/rh/devtoolset-7/root/usr/lib/gcc/x86_64-redhat-linux/7/../../../../bin/ld: cannot find -lgtest`  
找不到 -lgtest
> ```warning: '__HIP_PLATFORM_HCC__' macro redefined [-Wmacro-redefined]
> #define __HIP_PLATFORM_HCC__
>         ^
> <command line>:3:9: note: previous definition is here  
没有切换compiler  