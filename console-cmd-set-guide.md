----
## Content
* [wlan command set](#wlan-command-set) | [net command set](#net-command-set)
* [net command set](#net-command-set)
----
## Wlan Command Set
 * wlan station/hostap/monitor mode set   
   wlan station/hostap/monitor模式选择
```
 Usage: net mode <mode>
 Exmaple：
    net mode sta
    net mode ap
    net mode mon
```
 * wlan station connect command set  
   wlan station模式命令集
```
 Usage: net sta config <ssid> [psk]
 Description：this command only set the ssid and psk for station mode，you can execute ‘net sta enable’ to issue
 a connection to the access point
 Exmaple：
    net sta config ssid_example
    net sta config ssid_example psk_example

 Connect to the test AP(ssid:test_ssid， psk:12345678)
    net sta config test_ssid 12345678
    net sta enable
```
----
## Net Command Set