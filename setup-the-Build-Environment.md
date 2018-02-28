-----
## Content
* [On Windows / Windows平台](#on-windows)
* [On Linux / Linux平台](#on-linux)
-----
## On Windows
### 1. Install Cygwin / 安装Cygwin工具
  * Download Cygwin terminal tools from https://cygwin.com/install.html  
    从Cygwin官方网站下载Cygwin终端setup-x86.exe
  * Run setup-x86.exe or setup-x86_64.exe(for Windows 64-bit OS) to install the Cygwin package  
    运行setup-x86.exe安装Cygwin工具包（**注意：安装路径不要包含中文路径或者空格**）
  * Select packages we want to install(**make, git, wget, binutils， vim，etc.**)  
    选择想要安装的工具包（**make, git, wget, binutils， vim**等）  
    ![xcygwin-select-tools](https://github.com/XradioTech/XR871/wiki/images/cygwin-select-tools.png)
### 2. Download the toolchain / 下载安装工具链
  * Download the [ARM GCC Toolchain](https://launchpad.net/gcc-arm-embedded/4.9/4.9-2015-q2-update/+download/gcc-arm-none-eabi-4_9-2015q2-20150609-win32.exe).   
    下载[ARM GCC工具链安装文件](https://launchpad.net/gcc-arm-embedded/4.9/4.9-2015-q2-update/+download/gcc-arm-none-eabi-4_9-2015q2-20150609-win32.exe).
  * Run "gcc-arm-none-eabi-4_9-2015q2-20150609-win32.exe" to install the compiler  
    运行安装文件安装工具链
### 4. Setup the Build Environment / 设置编译环境
  * 
 