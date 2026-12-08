
# 先决条件
* 已安装 Docker && Docker-compose 

# 镜像名解释 && TAG 说明
| image name | description |
| --- | --- |
| beidou-server-all:\<version> | 带有版本号的稳定版(前端+后端，构建自主仓库release) |
| beidou-server:nightly | 每日构建的尝鲜版(后端) |
| beidou-ui:nightly     | 每日构建的尝鲜版(前端) |

**稳定版包括了前端和后端， 尝鲜版需要同时启动前端和后端容器**


关于尝鲜版的一些派生:

| runtime image   | architecture | tag                       |
| --------------- | ------------ | ------------------------- |
| temurin         | x86_64       | nightly, nightly-temurin  |
| temurin         | arm64        | nightly, nightly-temurin  |
| openj9          | x86_64       | nightly-openj9            |
| openj9          | arm64        | nightly-openj9            |

# 示例

使用稳定版

```shell
# 使用稳定的构建（github release） 

# docker.io 源
# sleepnap/beidou-server-all:<版本号>

# ghcr.io 源
# ghcr.io/beidoums/beidou-server-all:<版本号>

git clone https://github.com/BeiDouMS/BeiDou-docker && cd BeiDou-docker
# 一键创建容器并启动
sudo docker compose -f docker-compose-release.yml up -d
# 关闭服务
sudo docker compose -f docker-compose-release.yml stop
# 开启服务(需要创建过)
sudo docker compose -f docker-compose-release.yml start
# 重启服务
sudo docker compose -f docker-compose-release.yml restart
# 查看日志
sudo docker compose -f docker-compose-release.yml logs --tail 500


# 服务器配置文件位置
# beidou-server-nightly/application.yml

# 脚本位置
# beidou-server-nightly/scripts
# beidou-server-nightly/scripts-zh-CN

# wz位置
# beidou-server-nightly/wz
# beidou-server-nightly/wz-zh-CN
```


使用尝鲜版
 
```shell
# 要使用最新的构建 (每日定时构建)

# docker.io 源
# sleepnap/beidou-ui:nightly
# sleepnap/beidou-server:nightly
# sleepnap/beidou-server:nightly-openj9 (内存紧张的用户可以使用这个，配合mariadb)

# ghcr.io 源
# ghcr.io/beidoums/beidou-ui:nightly
# ghcr.io/beidoums/beidou-server:nightly
# ghcr.io/beidoums/beidou-server:nightly-openj9 (内存紧张的用户可以使用这个，配合mariadb)

git clone https://github.com/BeiDouMS/BeiDou-docker && cd BeiDou-docker

# 先修改 docker-compose-nightly.yml 中的 ip 设置 ...
# 若要访问管理页面， 还需设置app.vue
# 目前不用提供 nginx-ui.conf 了 

sudo docker compose -f docker-compose-nightly.yml up -d
sudo docker compose -f docker-compose-nightly.yml stop
sudo docker compose -f docker-compose-nightly.yml start
sudo docker compose -f docker-compose-nightly.yml restart
sudo docker compose -f docker-compose-nightly.yml logs --tail 500

# 服务器配置文件位置
# beidou-server-nightly/application.yml

# 脚本位置
# beidou-server-nightly/scripts
# beidou-server-nightly/scripts-zh-CN

# wz位置
# beidou-server-nightly/wz
# beidou-server-nightly/wz-zh-CN
```
## 很多人会出现的问题
**选人后出现断开连接问题** 请查看 [常见问题/陷阱](/BeiDouMS/BeiDou-docker/wiki/Common-pitfalls)

# 关于k8s部署
项目目录下 k8s/lb 有社区提供的方案供参考
