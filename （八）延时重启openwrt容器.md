
1. 上传reload_container.sh到/usr/bin  目录
然后修改脚本里面的相关变量，然后
chmod 755 /usr/bin/reload_container.sh
 
2. 上传reload_container.service到 /etc/systemd/system 目录
 
3. 手动测试脚本：
贝壳云开机后，手动运行：
/usr/bin/reload_container.sh
看看网络是否能通
 
4.如果脚本能用，则
systemctl enable reload_container.service
下次就能开机启动了