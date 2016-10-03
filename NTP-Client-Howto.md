## 用NTP Client解决时间不准的问题

1. 下载putty
2. 登录到 ssh 192.168.100.1 端口 22
3. 用户名 root 密码 xxx
4. 15.05 执行下列命令
  ```
opkg update
opkg install luci-app-ntpc luci-i18n-ntpc-zh-cn ntpclient
  ```

5. 14.07 执行下列命令
  ```
opkg update
opkg install luci-app-ntpc ntpclient
  ```

6. 浏览器打开http://192.168.100.1 登录后到 系统->时间同步 中查看