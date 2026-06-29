### 常见问题
- 选人后断开连接问题 检查 `compose.yml` 或 `application.yml` 中的 ip 配置， 前者优先级更高
- 修改 `compose.yml` 之后要使用 docker compose up -d 重建，并非简单重启
- 升级版本，游戏内容没变，镜像的行为没有对文件进行覆盖，建议更改目录后重建容器