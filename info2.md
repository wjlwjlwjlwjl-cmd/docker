# 

# # 一、docker compose

## ## 1.1 基本格式

```yaml
version: "3.8"
services: # 服务，可以存在多个
  servicename: # 服务名称，也是内部 bridge 网络可以使用的 DNS name，不是集群模式时相当于 docker run 时指定的名称
    image: # 镜像的名字
    command: # 可选，如果设置，覆盖容器启动的默认命令
    environment: # 环境变量，等价于 docker run 中通过 -e 设置
    volumes: # 可选，等价于 docker run 中 -v 绑定数据卷
    networks: # 可选，等价于 docker run 中 --network 指定网络
    ports: # 可选，等价于 docker run 中通过 -p 进行端口映射
    build: # 构建目录
    depends_on: #服务依赖配置
    env_file: # 环境变量文件
  # ...
volumes: # 可选，等价于 docker volumes create
networks: # 可选，等价于 docker network create
```
