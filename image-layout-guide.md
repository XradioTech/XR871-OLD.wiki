-----
## Content
* [XR871 Image Layout V1.0](#xr871-image-layout-v1-0)
* [XR871 Image Layout V2.0](#xr871-image-layout-v2-0)
* [XR871 Image Layout Elements](#xr871-image-layout-elements)
* [XR871 Image Configuration File(image.cfg)](#xr871-image-configuration-file)
* [XR871 Image Relationship](#xr871-image-relationship)
* [XR871 Image Reference Documents](#xr871-image-reference-documents)
-----
## XR871 Image Layout V1.0
![image_layout_v1.0](https://github.com/XradioTech/XR871/wiki/images/image-layout-v1.0.png)
## XR871 Image Layout V2.0
![image_layout_v2.0](https://github.com/XradioTech/XR871/wiki/images/image-layout-v2.0.png)
## XR871 Image Layout Elements
* **Bootloader**  
  Bootloader is used to load the app.bin of image0 into ram and execute the entry handler of application.  
 Bootloader用于将image1的app.bin加载到ram中，并执行应用程序的入口处理程序
* **Image0**  
  Image0 is a firmware package that includes applications, network and some other related binary files.  
  Image0是一个固件包，其中包括应用系统，网络系统和其他相关二进制文件
* **SysInfo Area**  
  Sysinfo is a data structure that contains information such as the WLAN MAC address and is stored in the Sysinfo area on flash.  
  sysinfo是一个数据结构，包含了诸如WLAN MAC地址之类的信息，并存储在flash上的sysinfo区域
  * The start address of the Sysinfo area is defined in [sysinfo.h](https://github.com/XradioTech/XR871/blob/master/03_SDK/xr871sdk/project/common/framework/sysinfo.h)  
    OTA区域的起始地址定义在[sysinfo.h](https://github.com/XradioTech/XR871/blob/master/03_SDK/xr871sdk/project/common/framework/sysinfo.h)中
* **OTA Area**  
  The OTA area is used to store OTA configuration information and guide the bootloader to load the latest firmware.  
  OTA区域用来存储OTA配置信息，并引导Bootloader加载最新的固件文件。
  * The start address of the ota area is defined in image.cfg  
    OTA区域的起始地址在image.cfg中定义
  ```
  {
    "magic"   :"AWIH",
    "version" :"0.3",
    "OTA"     :{"addr": "1024K", "size": "32K"},
    "count"   :7,
    "section" :[
		{"id": "0xa5ff5a00", "bin" :"boot.bin",	...},
     ......

  ```
* **Image1**  
  The Image1 is a firmware backup area for storing the firmware burned  during OTA upgrade.The Image0 and Image1 areas will be used alternately during the OTA upgrade. After the OTA upgrade is successful, the OTA configuration in OTA Area will be updated.  
  Image1是一个固件备份区，用于存储OTA升级期间刻录的固件。Image0和Image1区域在OTA升级时会交替使用，互做备份，升级成功后，OTA Area中的配置信息将同步更新。
## XR871 Image Configuration File
* magic - magic number, AWIH
* version - version number of image.cfg
* OTA - OTA Area start address and size definition
* count - the number of image sections
* section - the image detail infomation sections
    * id - the image id defined in <u>include/sys/image.h</u>
    * bin - the name of binary file
    * cert - the name of signed binary files with certificates, which is only used for secure boot.
    * flash_offs - the starting address of the binary file stored in FLASH, uint in KB.
    * sram_offs - the starting address of the binary file loaded in SRAM, uint in Byte.
    * ep - the entry point
    * attr - the attribute of this binary file
        * 0x00000001 - for normal file
        * 0x00000002 - for XIP file
        * 0x00000011 - for compressed file
![image.cfg](https://github.com/XradioTech/XR871/wiki/images/image-cfg.png)
## XR871 Image Relationship
![image_relation](https://github.com/XradioTech/XR871/wiki/images/image-relation.png)
## XR871 Image Reference Documents
* [XR871_Memory_Layout_Developer_Guide-CN.pdf](https://github.com/XradioTech/XR871/blob/master/03_SDK/XR871_Memory_Layout_Developer_Guide-CN.pdf)
* [XR871_Image_Developer_Guide-CN.pdf](https://github.com/XradioTech/XR871/blob/master/03_SDK/XR871_Image_Developer_Guide-CN.pdf)lob/master/03_SDK/XR871_Memory_Layout_Developer_Guide-CN.pdf)
* [XR871_Flash_Layout_Guide-CN.pdf](https://github.com/XradioTech/XR871/blob/master/03_SDK/XR871_Flash_Layout_Guide-CN.pdf)
* [XR871_Flash_Layout_Guide-CN-V1.1.pdf](https://github.com/XradioTech/XR871/blob/master/03_SDK/XR871_Flash_Layout_Guide-CN-V1.1.pdf)
* [XR871_OTA_Developer_Guide-CN.pdf](https://github.com/XradioTech/XR871/blob/master/03_SDK/XR871_OTA_Developer_Guide-CN.pdf)