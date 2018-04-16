----
## Content
* [Build Library / 编译库文件](#build-library)
* [Build ELF File / 编译可执行文件](#build-execute-and-link-format-elf-file)
* [Generate the Image File / 打包固件](#generate-image-file)
* [Build Library and Image File Together / 编译库文件并同时产生镜像文件](#build-library-and-image-file-together)
* [Build Bootloader / 编译bootloader](#build-bootloader)
----
## Build Library
**(in Cygwin or Ubuntu terminal and execute the following commands one by one)**
> cd project/prj-xxx/gcc  
> make lib_clean  
> make lib -j4
----
## Build Execute and Link Format(ELF) File
**(in Cygwin or Ubuntu terminal and execute the following commands one by one)**
> cd project/prj-xxx/gcc  
> make clean  
> make
----
## Generate Image File
**(in Cygwin or Ubuntu terminal and execute the following commands one by one)**
> cd project/prj-xxx/gcc  
> make image
----
## Build Library and Image File Together
**(in Cygwin or Ubuntu terminal and execute the following commands one by one)**
> cd project/prj-xxx/gcc  
> make build_clean  
> make build
----
## Generate the Bootloader
**(in Cygwin or Ubuntu terminal and execute the following commands one by one)**
> cd project/bootloader/gcc  
> make build_clean  
> make lib -j4  
> make  
> make install
