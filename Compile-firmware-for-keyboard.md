# Linux
### Install MPLAB X
* download MPLAB® X IDE v3.10 from http://www.microchip.com/pagehandler/en-us/family/mplabx/
* download MPLAB® XC8 Compiler v1.35 from http://www.microchip.com/pagehandler/en-us/devtools/mplabxc/home.html

### Burning firmware
Install utility for burn firmware to PIC18F2550 with Pickit 2

http://hsblog.mexchip.com/en/2010/07/how-to-use-the-pickit2-programmer-under-linux/
>     sudo ./pk2cmd -?v
>     Executable Version:    1.20.00
>     Device File Version:   1.55.00
>     OS Firmware Version:   2.32.00
>     sudo ./pk2cmd -PPIC18F2550 -GF/opt/pickit/build.hex

Help about using pk2cmd:
http://curuxa.org/en/Program_PICs_with_a_PICkit2_using_the_command_line_on_Linux

### Access to UART device from ordinary user (not admin)
http://unix.stackexchange.com/questions/14354/read-write-to-a-serial-port-without-root
>     usermod -a -G dialout MY_USER_NAME