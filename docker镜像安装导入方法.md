Openwrt 初始密码 password
本地镜像文件名：docker-img-openwrt-aarch64-r20.03.11.gz

导入方法1(本地镜像)： 把镜像用winscp拷入a精美冥币ian的任意目录，然后在ssh环境下
cd 该目录
gzip -dc docker-img-openwrt-aarch64-r20.03.11.gz | docker load

导入完成以后，用 docker images查看，应有如下信息：
root@aml:~# docker images
REPOSITORY                    TAG                 IMAGE ID            CREATED             SIZE
unifreq/openwrt-aarch64   r20.03.11             a214c528116b        18 hours ago        168MB


导入方法2（公开镜像):
docker pull unifreq/openwrt-aarch64:r20.03.11

导入完成后：
root@aml:~# docker images
REPOSITORY                    TAG                 IMAGE ID            CREATED             SIZE
unifreq/openwrt-aarch64   r20.03.11             a214c528116b        18 hours ago        168MB