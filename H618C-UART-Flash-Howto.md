 #H618C 串口刷机指南

## 0. 硬件信息：
  - BCM6359KFBG+BCM5325EKQMG+BCM4318KFBG+M13S2561616A+S29GL128P10TF
  - CFE版本:电信的1.0.37-10.3
  - 接口：1USB(还有一个PCB有预留口)+3LAN口+1WAN口+iTV+VoIP 按钮有WLAN+RESET+WPS
## 1. 准备工作：
  - 硬件准备：USB转TTL转接板，建议用PL2303或者CP2102系列
  - 软件准备Windows安装putty，Linux/OSX安装screen,并且搞清楚如何连接串口

## 2. 进入恢复固件模式
  - 打开机器，找到TTL口（接线顺序：打开上盖，网口侧在向上，LED侧向下，从上向下依次：RX/TX/GND/3.3(不接)
  - 运行串口程序，选择正确的设备，波特率115200
```
Linux:
> screen /dev/ttyUSB0 115200
```
  - 机器加电后串口程序应该可以看到输出提示：（如果没有看到输出，则要检查TTL接线顺序，板子TX接USB2TTL的RX）
```
*** Press any key to stop auto run (1 seconds) ***
```
  - 启动后看到上面一行时候只需敲任意键，即可终止启动，进入CFE 命令行界面了
  - 此时串口终端上可能要求输入密码，如果只是刷机，可以不输入。
  - 接下来可以通过用PC浏览器来进行刷固件操作了

## 3. 刷入固件 
  - 更改PC地址192.168.1.2/255.255.255.0
  - 连接路由器LAN4到PC网卡
  - 浏览器中打开192.168.1.1 即可看到刷机界面
  - 用户名密码 telecomadmin/telecomadmin
  - 选择固件上传: (openwrt-15.05.1/brcm63xx/rg100a)
  - 仔细观察串口终端输出中包含字符串，如果不是，请立即断电，重复上面步骤再刷即可。
```
Flashing root file system and kernel at 0xbe020000
```

## 4. 备份CFE及NVRAM 
刷机完毕后要及时备份CFE及NVRAM,通过OpenSSH或者串口输入下列命令
  - dd if=/dev/mtd0 of=/tmp/cfe.bin
  - dd if=/dev/mtd4 of=/tmp/nvram.bin
然后保存备份


## 附：CFE启动信息
```
Initializing Arena.
Initializing Devices.
Parallel flash device: name AM29LV320MT|S29GL128-A, id 0x2201, size 16384KB
Flash Layout: Boot[0,0xbe000000] Kern[1,0xbe020000]
              AuxFS[93,0xbeba0000] Misc[125,0xbefa0000] PSI[127,0xbefe0000]
Flash RootFS Partition Length: 12058624
CPU type 0x2A010: 300MHz, Bus: 133MHz, Ref: 64MHz
CPU running TP0
Total memory: 33554432 bytes (32MB)

Total memory used by CFE:  0x80401000 - 0x80529860 (1214560)
Initialized Data:          0x8041E740 - 0x80421060 (10528)

Board IP address                  : 192.168.1.1:ffffff00
Host IP address                   : 192.168.1.100
Gateway IP address                :
Run from flash/host (f/h)         : f
Default host run file name        : vmlinux
Default host flash file name      : bcm963xx_fs_kernel
Boot delay (0-9 seconds)          : 1
Board Id (0-8)                    : 96358VW2
Number of MAC Addresses (1-32)    : 11
Base MAC Address                  : 00:1f:a3:1f:46:ff
PSI Size (1-64) KBytes            : 24
Flash Block Size (1-128) in KBytes: 128
Auxillary File System Size Percent: 25
Main Thread Number [0|1]          : 0
```

闪存布局：
```
[    0.432000] 5 bcm63xxpart partitions found on MTD device 1e000000.nor
[    0.436000] Creating 5 MTD partitions on "1e000000.nor":
[    0.444000] 0x000000000000-0x000000020000 : "CFE"
[    0.448000] 0x000000020100-0x00000013ab97 : "kernel"
[    0.456000] 0x00000013ab97-0x000000fe0000 : "rootfs"
[    0.464000] mtd: device 2 (rootfs) set to be root filesystem
[    0.468000] 1 squashfs-split partitions found on MTD device rootfs
[    0.476000] 0x000000360000-0x000000fe0000 : "rootfs_data"
[    0.484000] 0x000000020000-0x000000fe0000 : "linux"
[    0.492000] 0x000000fe0000-0x000001000000 : "nvram"

root@MyWrt:~# cat /proc/mtd
dev:    size   erasesize  name
mtd0: 00020000 00020000 "CFE"
mtd1: 00123be2 00020000 "kernel"
mtd2: 00e9c31e 00020000 "rootfs"
mtd3: 00ae0000 00020000 "rootfs_data"
mtd4: 00fc0000 00020000 "linux"
mtd5: 00020000 00020000 "nvram"
```

PCB布局:

![PCB布局](https://img.pconline.com.cn/images/upload/upc/tx/itbbs/1110/28/c0/9422963_1319731464677_1024x1024.jpg)