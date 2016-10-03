# H618B TFTP刷机指南

1. windows安装tftp http://avtech.com/articles/162/how-to-enable-tftp-in-windows-versions-vista-and-above/
2. 设定windows 固定IP 192.168.1.100/255.255.255.0
3. 打开第一个cmd窗口，ping 192.168.1.1 -t
4. 打开第二个cmd窗口，输入下列命令 
  ```
tftp -i 192.168.1.1 put xxx.bin  (注意：这里的xxx.bin就是固件的文件名字，并且不要敲回车) 
  ```

5. OSX/Linux系统，打开Term，依次输入下列命令，每个命令后面敲回车 
  ```
tftp 192.168.1.1
bin
put xxx.bin  (注意：这里的xxx.bin就是固件的文件名字，并且不要敲回车)    
  ```

6. 将网线连接windows网口和路由器LAN口
7. 将路由器上电，同时手指准备按回车
8. 当第一个cmd窗口中的PING有TTL＝100返回的时候，马上在第二个窗口中敲回车

9. 等待几秒钟，TFTP会提示上传成功了xxx bytes。失败则会超时，重复上述步骤即可。
