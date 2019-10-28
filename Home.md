If you are using router for networking, you just need to connect each RaspberryPi to router by ethernet cable. 

If you want to setup WIFI, you can 
     
     edit /boot/wpa_supplicant.conf:
     
     country=TW
     ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
     update_config=1
     network={
        ssid="YourNetworkSSID" 
        psk="password"
     }


If you want setup each pi has its own ip address and run them via network switch - 

     edit /boot/dhcpcd.conf:

     interface eth0
     static ip_address=192.168.0.10/24	-  give each Pi different ip_address
     static routers=192.168.0.1
     static domain_name_servers=192.168.0.1 8.8.8.8


-----------------------------------------------------------------------------

**download ready made IMG file**

1. download IMG file from https://drive.google.com/open?id=1MOaQwpwyph-iFUvUefcCN_0_4U5F1_rd

2. flash it to SDcard
 
3. remember to setup network from SDcard or via terminal console

4. boot up your pi
        



