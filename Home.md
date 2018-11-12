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

13. setup internet configuration, you can setup that via terminal console or take out SDcard then read it by your computer

      option 1:
        edit /boot/dhcpcd.conf for static ip make all the pi in same network:
        






