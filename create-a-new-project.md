----
## Content
* [Create the Project / 创建工程](#create-the-project)
* [Create the Board Configuration / 创建工程板级配置](#create-the-board-configuration)
* [Configure the Project / 配置工程文件](#configure-the-project)
----
## Create the Project
1. Give the project a name, like MD01, storyteller-S1. Names like demoxxx, wlandemo1, audio2 are not recommended  
   给工程起个名字，建议和项目相关，比如MD01(模块工程）,storyteller-S1(故事机工程）, 随意的名字不推荐，比如demoxxx，wlandemo1（直接拷贝wlandemo），或者audio2这样不具备标识性的名字
2. Create the project directory, here we use 'prj-example' as the project name  
   参考wlan_demo工程创建工程目录，这里假设工程名为‘prj-example’
```
  (in Cygwin terminal or Ubuntu terminal)
  #cd your-SDK-path/XR871/03_SDK/xr871sdk/
  #cp -rf project/wlan_demo project/prj-example
```
3. modify the project name defined in project/prj-example/gcc/Makefile  
   修改project/prj-example/gcc/Makefile中定义的工程名
```
 (in project/prj-example/gcc/Makefile)
 17 # ----------------------------------------------------------------------------
 18 # project and objects
 19 # ----------------------------------------------------------------------------
 20 PROJECT := prj-example
```
----
## Create the Board Configuration
----
## Configure the Project
