## 用NTP Client解决时间不准的问题

1. 下载putty
2. 登录到 ssh 192.168.100.1 端口 22
3. 用户名 root 密码 admin
4. 15.05 执行下列命令
  ```
opkg update
opkg install luci-app-ntpc luci-i18n-ntpc-zh-cn ntpclient
  ```

5. 14.07 执行下列命令
  ```
opkg update
opkg install luci-app-ntpc luci-i18n-ntpc-chinese ntpclient
  ```
