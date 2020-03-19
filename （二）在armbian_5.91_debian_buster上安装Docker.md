
Get Docker CE for Debian（官方）
与论坛里用 get-docker.sh方法不同，适用于 Debian的以下版本：
    Buster 10
    Stretch 9 (stable) / Raspbian Stretch
 
1. 删除老版本
    apt-get remove docker docker-engine docker.io containerd runc
2. 准备工作
    apt-get install apt-transport-https ca-certificates curl gnupg2 software-properties-common
    curl -fsSL https://download.docker.com/linux/debian/gpg |  apt-key add -
3. 添加Docker软件源
   add-apt-repository \
   "deb [arch=arm64] https://download.docker.com/linux/debian \
   $(lsb_release -cs) \
   stable"
4. 刷新软件源
   apt update
5. 安装Docker CE
    apt-get install docker-ce docker-ce-cli containerd.io