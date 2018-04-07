----
## Content
* [wlan Mode Control command set](#wlan-mode-control-command-set) | [wlan Station Control command set](#wlan-station-control-command-set) | [wlan HostAP Control command set](#wlan-hostap-control-command-set)
----
## Wlan Mode Control Command Set
 * net mode \<mode\>
   > Description: switch wlan to specified work mode, like station mode, HostAP mode or monitor mode.
   > Example:  
   > - net mode sta
   > - net mode ap
   > - net mode monitor

----
## Wlan Station Control Command Set
 * net sta config \<ssid> [psk]
   > Description: configure the ssid and psk of the specified Access Point(AP) that you want to connect to. If the AP works in open mode, the psk is not needed.
   > Example:  
   > - net sta config abcd  
   > - net sta config abcd 12345678

   > **Note: we have to execute 'net sta enable' command after configuring the ssid and psk. When we want to connect to the test AP(ssid:abcd psk:12345678), we need to execute the following commands in turn  
   注意：在配置完station的ssid和psk之后需要调用net sta enable命令才能启动连接，以下是示例**  
   > - net sta config abcd 12345678
   > - net sta enable

 * net sta set \<field> \<value>
   > Description: set detailed configuration parameters used when the station device works with the specified Access Point.   
   > - net sta set ssid ssid_example
   > - net sta set psk psk_example  
   > - net sta set wep_key0 wep_key_example
   > - net sta set wep_key1 wep_key_example
   > - net sta set wep_key2 wep_key_example
   > - net sta set wep_key3 wep_key_example
   > - net sta set wep_key_index <0, 1, 2, 3>
   > - net sta set key_mgmt {WPA-PSK, NONE}
   > - net sta set pairwise {CCMP, TKIP, WEP40, WEP104, NONE}
   > - net sta set group {CCMP, TKIP, WEP40, WEP104, NONE}
   > - net sta set proto {WPA, RSN}
   > - net sta set auth_alg {OPEN, SHARED}
   > - net sta set ptk_rekey <seconds>
   > - net sta set scan_ssid (0, 1)

 * net sta get \<field>
   > Description: get detailed configuration parameters used when the station device works with the specified Access Point.   
   > - net sta get ssid
   > - net sta get psk  
   > - net sta get wep_key0
   > - net sta get wep_key1
   > - net sta get wep_key2
   > - net sta get wep_key3
   > - net sta get wep_key_index
   > - net sta get key_mgmt
   > - net sta get pairwise
   > - net sta get group
   > - net sta get proto
   > - net sta get auth_alg
   > - net sta get ptk_rekey
   > - net sta get scan_ssid
  
 * net enable/disable
   > Description: after setting the operating parameters, the workstation devices must be enabled before these parameters can take effect.

 * net sta scan once
   > Description: start a scan operation then the device will scan and generate the list of nearby Access Points.

 * net sta scan result <num>
   > Description: get the scan result after starting the scan operation, the \<num> is used to set the number of the APs you want to get.

 * net sta scan interval <sec>
   > Description: set the scan interval time.

 * net sta connect
   > Description: request a new connection.

 * net sta disconnect
   > Description: dissconnect the current connection.

 * net sta state
   > Description: check the state of the current connection.

 * net sta ap
   > Description: check the ap state of the current connection.
 * net ap config <ssid> [psk]
 * 		- net ap config ssid_example
 * 		- net ap config ssid_example psk_example

----
## Wlan HostAP Control Command Set