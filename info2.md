# 一、制作镜像

## 1.1 docker commit

```Shell
docker commit [OPTIONS] CONTAINER [REPOSITORY[:TAG]]
```

直接从某个容器中制作出来一个镜像，相对来说更加快捷，但是 `docker commit` 关注的点在于给一个正在运行的容器制作一份快照，而不是从零创建一个镜像

## 1.2 Dockerfile

### 1.2.1 为什么制作镜像更建议使用 Dockerfile？

1. Dockerfile 可以自动化构建，而使用 `docker commit`，需要先手动进入容器中完成相应构建后，再制作出来一个容器

2. Dockerfile 中，所有构建操作可复现、修改、检查，是透明的；但是 `docker commit` 并不会保留这些信息

3. Dockerfile 是文本文件，可以进行版本控制；`docker commit` 无法完成

4. Dockerfile 可以利用 docker 缓存，节省时间

5. `docker commit` 更偏向冗余，是给容器做一个快照，这时就更适合使用 `docker commit`

### 1.2.2 Dockerfile 常用指令

**FROM**

FROM 用来指定基础镜像，后续所有步骤都基于这个镜像操作。

FROM 可以有多个，但是最后只有一个生效，即最后的构建结果只基于最后一个 FROM，但是这不意味着前面的 FROM 都是没意义的，在需要多阶段构建的情况下，比如编译环境和运行环境分离的情况下，就需要多个 FROM

```Dockerfile
FROM ubuntu:22.04
```

**LABEL**

指定镜像的附加信息，通过键值对的方式实现，比如

```Dockerfile
LABEL author="wjl" company="com.fudan"
```

这些镜像附加信息，可以通过 `docker image inspect` 查看

**ENV**

用来指定环境变量，在制作出的镜像、通过镜像构建的容器中都将保留；可以在构建容器时通过 `-e` 覆盖。

```Dockerfile
ENV WEB_ROOT=/data/web/www/
```

使用环境变量，通过与 Bash Script 相同的方式进行，例如

```Dockerfile
ADD https://nginx.org/download/${NGINX_VERSION}.tar.gz ./src
```

**COPY**

将一个宿主机文件拷贝到镜像目录，格式为

```Dockerfile
COPY <src> <dst>
```

有以下几点需要注意

1. `src` 必须在 dockerfile 所在目录的子目录中，即必须是 build 上下文中的路径

2. 如果 `src` 是目录，那么会递归拷贝目录中的所有目录和文件，同时 `src` 本身不会被复制

3. 如果 `src` 有多个，或者使用了通配符，那么 `dst` 必须是目录，而且以 `/` 结尾

4. 如果 `dst` 事先不存在，那么将创建

**ADD**

相当于 plus 版本的 COPY，格式为

```Dockerfile
ADD <url> <dst>ADD <file> <dst>
```

ADD 有两种表现：

1. 如果给定 `src` 为 `url`，将下载指定资源到 `dst`

2. 如果给定 `src` 为文件，则将指定文件拷贝到 `dst`；如果其为压缩包（如 tar），将先进行解压

**WORKDIR**

为 CMD、ADD、COPY、RUN 等指定工作目录，默认是 `/`；如果给相对路径，那么将相对上一个 WORKDIR

```Dockerfile
WORKDIR /aWORKDIR bWORKDIR C# 最后，所处的目录就是 /a/b/C
```

**RUN**

在镜像构造阶段执行命令。Dockerfile 相对于 `docker commit`，这些命令就是一大优势：可见、可修改

```Dockerfile
RUN <command>RUN ["executable"，"param1", "param2"]
```

如果通过 `docker commit` 进行，这些都可以对应懂啊手动执行容器环境搭建的命令

**CMD**

在构造完成的镜像创建容器时执行命令，在一个 Dockerfile 中只可以有一个（只有最后一个生效）

```Dockerfile
CMD <command>CMD ["executable", "param1", "param2"]
```

**ENTRYPOINT**

用来指定容器的启动命令，让容器像一个可执行命令一样，在一个 Dockerfile 中只可以有一个

```Dockerfile
ENTRYPOINT <command>ENTRYPOINT ["executable", "param1", "param2"]
```

> CMD 和 ENTRYPOINT 的区别
>
> 1. CMD 可以被 docker run 的参数覆盖，而 ENTRYPOINT 不会，除非使用 --entrypoint 修改
>
> 2. CMD 和 ENTRYPOINT 可以结合在一起使用，此时 ENTRYPOINT 用来指定命令，CMD 用来提供参数。此时参数也可以在 docker run 中被参数覆盖

**EXPOSE**

对容器会监听的端口进行声明，并不会实际建立端口映射，而是作为镜像构造者对镜像使用者的提示，哪些端口需要进行映射供给外界访问

```Dockerfile
EXPOSE 80/tcp
```

**ARG**

ARG 也用来指定变量，但是 ARG 并不会像 ENV 一样将变量保存到镜像和容器运行时

```Dockerfile
ARG UBUNTU_VERSION=22.10ARG DEBIAN_VERSION
```

- ARG，定义之前为空

- ARG，可以指定默认值

- 可以通过 --build-arg 在根据镜像构建容器时可以进行修改

**USER**

指定容器运行时的用户，默认是 root

```Dockerfile
USER <user>[:<group>]USER <uid>[:<gid>]
```

**VOLUME**

声明一个匿名卷，但是并不会进行实际的绑定，用来进行构建容器时没有指定 `-v` 的保险（比如 mysql 不能因为容器没了导致数据没了），即会被构建容器时的 `-v` 选项覆盖

```Dockerfile
VOLUME ["/var/lib/mysql"]
```

**SHELL**

用来指定 RUN、CMD、ENTRYPOINT 的 shell，在 Windows 这种有 cmd 和 powershell 两个 shell 的系统常用

```Dockerfile
SHELL ["/bin/bash", "-cvx"]
```

**HEALTHCHECK**

对创建的容器进行检查确保可以正常使用，有如下参数

- `--interaval` 每次检查间隔时间，默认是 30s

- `--timeout`，每次检查超时时间，默认是 30s

- `--retries`，重试次数，默认 3 次

- `--start-period`，在容器创建完成后等多长时间再进行检查，默认是 0s

- 退出码，0 表示 healthy，1 表示 unhealthy，其他的退出码留给 docker 使用，所以可以写为：`HEALTHCHECK --interval=5m --timeout=3s CMD curl -f http://localhost/ || exit 1`

**ONBUILD**

设置一个触发器，当使用现在构建的镜像作为基础镜像时，会触发后面的指令

```Dockerfile
ONBUILD RUN echo "on build" >> /tmp/build.txt
```

**STOPSIGNAL**

发送系统指令到容器，需对应到系统的指令编号

```Dockerfile
STOPSIGNAL 9
```

Linux 提供的指令可以通过 `kill -l` 查看

```Shell
11:25:49 root@DESKTOP-OFM10JG db ±|master ✗|→ kill -l 1) SIGHUP       2) SIGINT       3) SIGQUIT      4) SIGILL       5) SIGTRAP 6) SIGABRT      7) SIGBUS       8) SIGFPE       9) SIGKILL     10) SIGUSR111) SIGSEGV     12) SIGUSR2     13) SIGPIPE     14) SIGALRM     15) SIGTERM16) SIGSTKFLT   17) SIGCHLD     18) SIGCONT     19) SIGSTOP     20) SIGTSTP21) SIGTTIN     22) SIGTTOU     23) SIGURG      24) SIGXCPU     25) SIGXFSZ26) SIGVTALRM   27) SIGPROF     28) SIGWINCH    29) SIGIO       30) SIGPWR31) SIGSYS      34) SIGRTMIN    #...
```

### 1.2.3 空悬镜像与中间镜像

空悬镜像是仓库和标签都为 none 的镜像，这种镜像可以认为是无用的镜像，主要会因为两种操作产生

1. docker pull 获取了更新版本的镜像，旧的镜像名转移到了新的镜像上，旧的镜像名被取消

2. docker build 也会通过类似的方式导致这种问题

查看空悬镜像

```Shell
docker image ls -f dangling=true 
```

中间镜像是某些镜像所依赖的镜像。虽然这些镜像没有标签，但这是 docker 为了加速镜像构建并重复利用镜像资源而采取的方式，不应进行删除，也没有必要，因为相同的层智慧存储一遍。

查看中间镜像，使用 `docker images -a`。
