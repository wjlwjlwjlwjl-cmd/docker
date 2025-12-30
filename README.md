dd 命令
dd if=input_file_name of=output_file_name bs=8k(一次读写的大小，也可以设置为ibs obs cbs-conv) conv=(ucase lcase...) count=num(多少块)

df 打印文件系统信息
-h 以适合人类阅读的语言展示（mb、gb） -H 以1000进制展示数据
-t 文件系统类型，如ext4
-T 显示文件类型

mkfs 格式化
mkfs -t ext4 imgname
如果是创建格式化文件的话，哪么需要在最后直接加上大小，单位时kb

mount挂载和现实挂载信息
mount -t指明要查看的挂载类型
mount file_to_mount mount_point来对磁盘进行挂载
控制组cgroups
用来限制容器的各种性能上线。
查看cgroups文件的挂载位置
mount | grep cg，进入相应位置之后在这里即可对性能做出修改

lxc: LinuX Container
安装lxc lxc-templates bridge-util，在/usr/share/lxc/templates可以查看支持的发行版的容器
lxc-create -t ubuntu -n host_name
lxc-ls -f 查看容器状态，有ssh的可以直接使用ipv4地址链接
lxc-start -n host_name -d
lxc-attach -n host_name --clear-env -- /bin/bash
lxc-stop -n host_name
lxc-destroy -n host_name