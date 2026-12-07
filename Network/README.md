# **Networking Configuration**

### **Devices**

| No. | Type | Device |
| :----------- | :------------:| -------------: |
|   1   |    Router    | Xiaomi Mi 4A Gigabit Edition |
|   2   |        |  |

## 

### **1. Router - Xiaomi Mi 4A Gigabit Edition**

Specification:

<table>
  <tr>
    <td>Model</td>
    <td>Mi Router 4A</td>
  </tr>
  <tr>
    <td>Version</td>
    <td>Gigabit Edition</td>
  </tr>
  <tr>
    <td>CPU</td>
    <td>MediaTek MT7621AT</td>
  </tr>
  <tr>
    <td>CPU MHz</td>
    <td>880</td>
  </tr>
  <tr>
    <td>CPU Cores</td>
    <td>2</td>
  </tr>
  <tr>
    <td>RAM MB</td>
    <td>128</td>
  </tr>
  <tr>
    <td>Flash MB</td>
    <td>16</td>
  </tr>
  <tr>
    <td>Ethernet</td>
    <td>	3x 10/100/1000 BASE-TX Ethernet Interface (1x WAN, 2x LAN)</td>
  </tr>
  <tr>
    <td>Firmware</td>
    <td>OpenWrt 25.12.2</td>
  </tr>
</table>

#### **Installation**

Source: [MrTaiKe/Action_OpenWrt_Xiaomi_R4AGv2](https://github.com/MrTaiKe/Action_OpenWrt_Xiaomi_R4AGv2)

1. Unplug the router's power cable, press and hold the **Reset** button, then plug the power cable back in.
2. Verify the connection with `ping 192.168.1.1` — if it responds, the router has entered recovery/bootloader mode.
3. Connect to the router via `telnet`.
4. Start a local web server on laptop so the router can download the OpenWrt `.bin` file.
   
   ```
   python3 -m http.server 8080
   ```
5. Download the file ( in openwrt via telnet )
   
   ```
   wget http://192.168.1.150:8080/[FILE.bin
   ```
6. Run this commands to flash and boot the firmware:
   
   ```sh
   flash erase 0x180000 0x900000
   flash write 0x180000 0x80001000 0x900000
   boot flash 0x180000
   ```

#### **Configuration (`uci-defaults`)**

```
#!/bin/sh

# System
uci set system.@system[0].hostname='pukis-rt'
echo 'root:[ADMIN_PASSWORD]' | chpasswd

# LAN
uci set network.lan.proto='static'
uci set network.lan.ipaddr='192.168.25.1'
uci set network.lan.netmask='255.255.255.0'

# DHCP Server
uci set dhcp.lan.interface='lan'
uci set dhcp.lan.ignore='0'

# 2.4 GHz WiFi
uci set wireless.radio0.disabled='0'
uci set wireless.default_radio0.device='radio0'
uci set wireless.default_radio0.mode='ap'
uci set wireless.default_radio0.network='lan'
uci set wireless.default_radio0.ssid='pukis'
uci set wireless.default_radio0.encryption='psk2'
uci set wireless.default_radio0.key='[WIFI_PASSWORD]'
uci set wireless.default_radio0.disabled='0'

# 5 GHz WiFi
uci set wireless.radio1.disabled='0'
uci set wireless.default_radio1.device='radio1'
uci set wireless.default_radio1.mode='ap'
uci set wireless.default_radio1.network='lan'
uci set wireless.default_radio1.ssid='pukis-5G'
uci set wireless.default_radio1.encryption='psk2'
uci set wireless.default_radio1.key='[WIFI_PASSWORD]'
uci set wireless.default_radio1.disabled='0'

# Commit configurations
uci commit system
uci commit network
uci commit dhcp
uci commit wireless

exit 0
```

