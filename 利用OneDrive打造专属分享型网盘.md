docker run -d \
  --name oneindex \
  -p 8086:80 \
  --restart=always \
  -v ~/oneindex/config:/var/www/html/config \
  -v ~/oneindex/cache:/var/www/html/cache \
  -e REFRESH_TOKEN='0 * * * *' \
  -e REFRESH_CACHE='*/10 * * * *' \
  lstcml/oneindex


浏览器中输入http://192.168.8.8:8086即可见证奇迹

