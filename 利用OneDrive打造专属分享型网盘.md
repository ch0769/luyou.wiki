docker run -d \
  --name oneindex \
  -p 8086:80 \
  --restart=always \
  -v ~/oneindex/config:/var/www/html/config \
  -v ~/oneindex/cache:/var/www/html/cache \
  -e REFRESH_TOKEN='0 * * * *' \
  -e REFRESH_CACHE='*/10 * * * *' \
  lstcml/oneindex


浏览器中输入  http://192.168.8.8:8086

后台
http://192.168.123.24:8086/?/admin/
初始登陆密码 oneindex
前台


REFRESH_TOKEN：使用crontab进行token更新，默认0 * * * *，即每小时更新一次

REFRESH_CACHE：使用crontab进行缓存更新，默认*/10 * * * *，即每10分钟更新一次
