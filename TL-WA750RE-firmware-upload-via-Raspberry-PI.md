===========================================
TL-WA750RE firmware upload via Raspberry PI
===========================================

aquire a firmware.bin

determine if it contains u-boot:
xxd -b -s 0x20200 firmware.bin | less
if the ascii decode at the right side shows something like: "TP-LINK Technologies...", it does contain, we need to strip the first 0x20200 bytes:
dd if=orig.bin of=stripped.bin skip=257 bs=512

make a tftp server:

sudo apt install xinitd tftpd tftp

write file '/etc/xinetd.d/tftp' with content:

service tftp
{
    socket_type     = dgram
    protocol        = udp
    port            = 69
    wait            = yes
    user            = pi
    server          = /usr/sbin/in.tftpd
    server_args     = /tftpboot
    disable         = no
}

create dir with all permissions and proper owner:
mkdir /tftpboot
sudo chmod 777 -R /tftpboot
sudo chown pi:pi -R /tftpboot

restart service:
/etc/init.d/sudo ./xinitd restart

copy firmware to /tftpboot

run a serial terminal on the proper USB channel (maybe ttyUSB0) in 8N1 mode (8 bit, no parity, stop bit 1) with baud rate 115200, ie.:
minicom -D /dev/ttyUSB0 -b 115200

open the router's welded case somehow

connect the PCB board via USB-serial cable (3.3V) 
maybe soldering is needed

pins from up to down (connector is down):
Vcc
GND
RX
TX

caution: high voltage when operated from mains!
connect to mains

in the serial terminal you should see u-boot starting, when "Autostart in 1s..." appears type: tpl

you are in u-boot's command prompt, type the followings:

tftpboot 0x81000000 firmware_filename
<file uploads to RAM>

erase 0x9f020000 +0x3C0000
<flash ereased>

cp.b 0x81000000 0x9f020000 0x3C0000
<firmware from RAM copied to flash>

bootm 0x9f020000
<firmware starts>

done