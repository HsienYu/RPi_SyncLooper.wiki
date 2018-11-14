Welcome to the RPi_SyncLooper wiki!

**Install from new Raspbian IMG file:** 

1. Download RASPBIAN STRETCH LITE from https://www.raspberrypi.org/downloads/raspbian/

2. Flash IMG file to SDcard by https://www.balena.io/etcher/ or any other software or terminal

3. Boot up your RaspberryPi and prepare your usb keyboard. 

4. type pi as user account and raspberry as passwd

5. install git, type sudo apt-get install git then y yes

6. Git clone repository, type git clone https://github.com/HsienYu/RPi_SyncLooper.git

7. go to directory, type cd RPi_SyncLooper

8. make install.sh executable, type sudo chmod +x install.sh

9. make root password, type sudo passwd then type your password that you want

10. as root, type sudo su then type password which you just decide

11. run install.sh, type ./install.sh

12. done!

13. you can setup that via terminal console or take out SDcard(/boot partition) via your computer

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

1. download IMG file from https://drive.google.com/open?id=10wEXzkD2qDfRM4u9-yevPR09CQiCEB8p

2. flash it to SDcard
 
3. remember to setup network from SDcard or via terminal console

4. boot up your pi
        



