----
## Content
* [WLAN Mode Control](#wlan-mode-control-command-set) | [WLAN Station Control](#wlan-station-control-command-set) | [WLAN HostAP Control](#wlan-hostap-control-command-set)
* [ping](#ping) | [iperf](#iperf) |  [SNTP](#sntp) |  
* [SmartLink](#smart-link) | [SmartConfig](#smart-config) | [Airkiss](#airkiss)
* [CedarX](#CedarX-command-set) | [Audio](#Audio-command-set)
----
## Wlan Mode Control Command Set
 * net mode \<mode\>
   > Description: switch wlan to specified work mode, like station mode, HostAP mode or monitor mode.
   > Example:  
   > - net mode sta
   > - net mode ap
   > - net mode monitor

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
   > - net sta set ptk_rekey \<seconds>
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

 * net sta scan result \<num>
   > Description: get the scan result after starting the scan operation, the \<num> is used to set the number of the APs you want to get.

 * net sta scan interval \<sec>
   > Description: set the scan interval time.

 * net sta connect
   > Description: request a new connection.

 * net sta disconnect
   > Description: dissconnect the current connection.

 * net sta state
   > Description: check the state of the current connection.

 * net sta ap
   > Description: check the ap state of the current connection.

## Wlan HostAP Control Command Set
 * net ap config \<ssid> [psk]
   > Description: configure the ssid and psk of the specified Access Point(AP) that you want to set. If the AP works in open mode, the psk is not needed.
   > Example:  
   > - net ap config abcd  
   > - net ap config abcd 12345678

   > **Note: we have to execute 'net ap enable' command after configuring the ssid and psk. When we want to start an AP(ssid:abcd psk:12345678), we need to execute the following commands in turn  
   注意：在配置完AP模式的ssid和psk之后需要调用net ap enable命令才能启动连接，以下是示例**  
   > - net ap config abcd 12345678
   > - net ap enable

 * net ap set \<field> \<value>
   > Description: set detailed configuration parameters used when the AP works.
   > - net ap set ssid ssid_example
   > - net ap set psk psk_example
   > - net ap set key_mgmt {WPA-PSK, NONE}
   > - net ap set wpa {CCMP, TKIP, NONE}
   > - net ap set rsn {CCMP, TKIP, NONE}
   > - net ap set proto <NONE, {WPA, RSN}>
   > - net ap set auth_alg {OPEN}
   > - net ap set group_rekey \<seconds>
   > - net ap set strict_rekey <0, 1>
   > - net ap set gmk_rekey \<seconds>
   > - net ap set ptk_rekey \<seconds>
   > - net ap set hw_mode <b, g>
   > - net ap set 80211n <0, 1>
   > - net ap set channel <1 ~ 13>
   > - net ap set beacon_int <15 ~ 65535>
   > - net ap set dtim <1 ~ 255>
   > - net ap set max_num_sta \<num>

 * net ap get \<field>
   > Description: get detailed configuration parameters used when the AP works.
   > - net ap get ssid
   > - net ap get psk
   > - net ap get key_mgmt
   > - net ap get wpa
   > - net ap get rsn
   > - net ap get proto
   > - net ap get auth_alg
   > - net ap get group_rekey
   > - net ap get strict_rekey
   > - net ap get gmk_rekey
   > - net ap get ptk_rekey
   > - net ap get hw_mode
   > - net ap get 80211n
   > - net ap get channel
   > - net ap get beacon_int
   > - net ap get dtim
   > - net ap get max_num_sta

 * net ap enable/disable/reload
   > Description: after setting the operating parameters, the work AP must be enabled before these parameters can take effect. If the AP already works, you can execute 'reload' command to make the new parameters take effect.

 * net ap sta num
   > Description: check the number of the stations that connect to this AP.
 
 * net ap sta info \<num>
   > Description: show the information of the stations that connect to this AP. 'num' is the number of the stations that you want to show.

## Ping
 * net ping target_name \<count>
   > Description: execute a ping operation to the target device. \<count> is the timeout count.  
   > Example: net ping 192.168.1.1 10

## iPerf
 * net iperf [-s|-c host] [options]
   > Description: iperf  is  a  tool for performing network throughput measurements.  It can test either TCP or UDP throughput.  To perform an iperf test the user must establish both a server (to
       discard traffic) and a client (to generate traffic).  
   > 
   > Client/Server:  
   >
   > -f, --format    [kmKM]   format to report: Kbits, Mbits, KBytes, MBytes  
   > -i, --interval  #        seconds between periodic bandwidth reports  
   > -p, --port      #        server port to listen on/connect to  
   > -u, --udp                use UDP rather than TCP  
   > -C, --compatibility      for use with older versions does not sent extra msgs  
   >
   > Server specific:  
   > 
   > -s, --server             run in server mode  
   >
   > Client specific:  
   > 
   > -c, --client    \<host>   run in client mode, connecting to \<host>  
   > -t, --time      #        time in seconds to transmit for (default 10 secs)   
   >
   > Example:  
   > net iperf -s -p 5002 -i 1 -f K  
   > net iperf -c 192.168.xxx.xxx -p 5003 -i 1 -f K -t 30  

## SNTP
 * net sntp
   > Description: sntp  is  a  tool for getting the network time with the simple network time protocol.  
   > Example:   
   #net sntp  
   \<ACK> 200 OK  
   \<net> \<sntp> \<request>  
   \<net> \<sntp> \<response : success>  
   sntp(0  4  8 14:7:52 18)  // the current time is 14:7:52 in April 8

## Smart Link
* net smartlink start
   > Description: start SmartConfig and Airkiss simultaneously.  
* net smartlink stop
   > Description: stop the running task.  
* net smartlink set_airkiss_key \<key>
* net smartlink set_smartconfig_key \<key>
   > Description: set the key used for smartconfig or airkiss.  

## Smart Config
* net smartconfig start
   > Description: start a SmartConfig task.  
* net smartconfig stop
   > Description: stop the running smartconfig task.  
* net smartconfig set_smartconfig_key \<key>
   > Description: set the key used for smartconfig.  

## Airkiss
* net airkiss start
   > Description: start a airkiss task.  
* net airkiss stop
   > Description: stop the running airkiss task.  
* net airkiss set_airkiss_key \<key>
   > Description: set the key used for airkiss.  


