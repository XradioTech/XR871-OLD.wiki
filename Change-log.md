-------------
# SDK V1.1.0 Release Log
Description: Update SDK code to V1.1.0

From: 90b32d6f2e7d6c3e8dd013545de49f9aaa3dffd9(xradio_iot_wlan_sdk-1.1.0-20180126)
Function:
1. support lwip2.0.3, use lwip1.4.1 by default, define "export __CONFIG_LWIP_V1 := n" in localconfig.mk to enable it
2. support libwebsocket client and server
3. add wlan user config api to change the wlan powermode, ap dtim interval, ampdu tx number, etc.
4. optimize AP compatibility for smartconfig
5. update wlan firmware for better stability
6. update mkimage tool for ubuntu 32bit/64bit OS
7. update link script file *.ld to move more code to xip section for each projects
8. add pm example
9. modify WEP key format
10. check sysinfo address when system starts up
11. update dhcpd for lwip2.0.3
12. update iperf implimentation and iperf commands for executing multi iperf tasks
13. fixup sysctrl bug
14. fixup nopoll and httpc bugs
15. fixup cedarx bugs
