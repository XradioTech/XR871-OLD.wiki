-----
## Content
* [PhoenixMC](#PhoenixMC)
* [PhoenixMC_u](#PhoenixMC_u)
* [efuse oem tool](#efuse-oem-tool)
-----
## PhoenixMC
Windows版的刷机工具
![PhoenixMC](https://github.com/XradioTech/XR871/wiki/images/phoenixmc.png)
* 串口设置 - 设置COM端口及波特率
* 选择固件 - 选择XR871的软件镜像
* 升级固件 - 点击开始升级
* 固件信息 - 显示固件的打包信息
* 进度显示 - 刷机过程状态显示
* 请参考[《XR871_phoenixMC_User_Guide-CN.pdf》](https://github.com/XradioTech/XR871/blob/master/03_SDK/XR871_phoenixMC_User_Guide-CN.pdf)
-----
## PhoenixMC_u
Ubuntu版的命令行刷机工具，该工具基于命令行，通过Settings.ini来配置刷机参数
* Settings.ini  
  - [comm]  
    - strComDev - 串口路径，如/dev/ttyUSB0
    - iBaud     - 设置波特率，如921600， 115200
  - [log]  
    - strLogFile - 刷机log路径
  - [firmware]  
    - strImagePath - 871固件路径
    - strEtfImagePath - 871 ETF RF测试固件路径
  - [setting]  
    - bReadAndCheck - 刷机读内容检查
    - bUpdateChangeOnly- 使能只烧写更新的内容
    - bEtfFw - 选择ETF固件
    - bLogLevel - log记录等级
* help内容
也可通过单项指定参数来刷机
![phoenixmc_u_help](https://github.com/XradioTech/XR871/wiki/images/phoenixmc_u_help.png)
* 请参考[《XR871_phoenixMC_u_User_Guide-CN.pdf》](https://github.com/XradioTech/XR871/blob/master/03_SDK/XR871_phoenixMC_u_User_Guide-CN.pdf)





