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
1. modify the board name defined in project/prj-example/gcc/localconfig.mk  
   修改project/prj-example/gcc/localconfig.mk中定义的板级命名
```
  (in project/prj-example/gcc/localconfig.mk)
  5 # ----------------------------------------------------------------------------
  6 # board definition
  7 # ----------------------------------------------------------------------------
  8 __PRJ_CONFIG_BOARD := xr871_xxx
```
2. create the board directory in project/common/board/xr871-xxx  
   在project/common/board/下创建板级目录xr871-xxx
3. create the board configs in project/common/board/xr871-xxx/board_config.c  
   创建板级配置project/common/board/xr871-xxx/board_config.c  
4. modify the pin multiplexing define in board_config.c  
   修改board_config.c中的GPIO映射信息, **注意不要重复定义**
```
 37 static const GPIO_PinMuxParam g_pinmux_uart0[] = {
 38         { GPIO_PORT_B, GPIO_PIN_0,  { GPIOB_P0_F2_UART0_TX,   GPIO_DRIVING_LEVEL_1, GPIO_PULL_UP } }, /* TX */
 39         { GPIO_PORT_B, GPIO_PIN_1,  { GPIOB_P1_F2_UART0_RX,   GPIO_DRIVING_LEVEL_1, GPIO_PULL_UP } }, /* RX */
 40 };
 41
 42 static const GPIO_PinMuxParam g_pinmux_uart1[] = {
 43         { GPIO_PORT_A, GPIO_PIN_17, { GPIOA_P17_F5_UART1_TX,  GPIO_DRIVING_LEVEL_1, GPIO_PULL_UP } }, /* TX */
 44         { GPIO_PORT_A, GPIO_PIN_18, { GPIOA_P18_F5_UART1_RX,  GPIO_DRIVING_LEVEL_1, GPIO_PULL_UP } }, /* RX */
 45 };
 46
 47 static const GPIO_PinMuxParam g_pinmux_dmic[] = {
 48         { GPIO_PORT_A, GPIO_PIN_21, { GPIOA_P21_F3_DMIC_CLK,  GPIO_DRIVING_LEVEL_1, GPIO_PULL_NONE } },
 49         { GPIO_PORT_A, GPIO_PIN_22, { GPIOA_P22_F3_DMIC_DATA, GPIO_DRIVING_LEVEL_1, GPIO_PULL_NONE } },
 50 };
```
----
## Configure the Project
