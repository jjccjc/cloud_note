#                             kvm安装及操作

### 1、环境准备

#### 1 .1 vmware安装centos7

 CPU一核 内存4G 硬盘40G 镜像选择CentOS7 要开启**CPU虚拟化**	

![image-20260106140402514](C:\Users\16791\AppData\Roaming\Typora\typora-user-images\image-20260106140402514.png)

#### 1.2 替换阿里yum源

```shell
curl -o /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo
```

#### 1.2 kvm虚拟机下载

下载kvm相关工具

```shell
yum install libvirt virt-install qemu-kvm -y
```

工具解释：

libvirt：虚拟机管理工具

virt-install：虚拟机安装工具

qemu-kvm：虚拟磁盘管理工具



### 2、kvm安装步骤

#### 2.1 启动livbirt

```shell
systemctl start libvirtd   #启动livbirt
systemctl enable libvirtd   #开机自启动livbirt
```

#### 2.2 获取镜像文件

```shell
wget https://mirrors.huaweicloud.com/centos/7/isos/x86_64/CentOS-7-x86_64-DVD-2009.iso
```

####  2.3 创建kvm虚拟机

```shell
virt-install --virt-type kvm --os-type=linux --os-variant rhel7 --name centos7 --memory 1024 --vcpus 1 --disk /opt/centos2.raw,format=raw,size=10 --cdrom /opt/CentOS-7-x86_64-DVD-2009.iso --network network=default --graphics vnc,listen=0.0.0.0 --noautoconsole
```

命令解释：

--virt-type kvm    虚拟化的类型(qemu)
--os-type=linux    系统类型
--os-variant rhel7 系统版本
--name centos7     虚拟机的名字 （必须唯一）
--memory 1024      虚拟机的内存
--vcpus 1          虚拟cpu的核数
--disk /opt/centos2.raw,format=raw,size=10（必须唯一）
--cdrom /opt/CentOS-7-x86_64-DVD-2009.iso 
--network network=default   使用默认NAT的网络
--graphics vnc,listen=0.0.0.0 
--noautoconsole （可有可无）

#### 2.4 kvm虚拟机的virsh日常管理和配置

列表list（--all）
开机start
关机shutdown(虚拟机有系统)
拔电源关机destroy
重启reboot(虚拟机有系统)

导出配置dumpxml  例子：virsh dumpxml centos7 >centos7-off.xml
删除undefine  推荐：先destroy，在undefine
导入配置define 
修改配置edit(自带语法检查)  虚拟关机再开,才生效
重命名domrename （低版本不支持）

挂起suspend
恢复resume
查询vnc端口号vncdisplay

kvm虚拟机开机启动
kvm运行业务程序
开机启动autostart，前提：systemctl enable libvirtd；
取消开机启动autostart --disable

#### 2.5 console控制台登录

```shell
在kvm创建的虚拟机上输入开启console功能
grubby --update-kernel=ALL --args="console=ttyS0,115200n8"  
reboot
```

### 3、qemu磁盘工具和virsh快照管理

raw：  俗称裸格式，占用空间比较大，不支持快照功能，不方便传输 ,读写性能较好     总50G，用1G，传输50G 
qcow2： 是qcow（copy on write）的升级版,占用空间小，支持快照，性能比raw差一点，方便传输  总50G，用1G，传输1G

virt-install --virt-type kvm --os-type=linux --os-variant rhel7 --name centos7 --memory 1024 --vcpus 1 **--disk /opt/centos2.raw,format=raw**,size=10 --cdrom /opt/CentOS-7-x86_64-DVD-1708.iso --network network=default --graphics vnc,listen=0.0.0.0 --noautoconsole

virt-install --virt-type kvm --os-type=linux --os-variant rhel7 --name centos7 --memory 1024 --vcpus 1 **--disk /opt/oldboy.qcow2,format=qcow2**,size=10 --cdrom /data/CentOS-7.2-x86_64-DVD-1511.iso --network network=default --graphics vnc,listen=0.0.0.0 --noautoconsole

#### 3.1 qemu磁盘工具常用命令

qemu-img   info，create，resize，convert

查看虚拟磁盘信息

```shell
qemu-img info  test.qcow2
```

创建一块qcow2格式的虚拟硬盘：

```shell
qemu-img create -f qcow2 test.qcow2 2G
```

调整磁盘容量

```shell
qemu-img resize test.qcow2 +20G   #test.qcow2增加20G硬盘大小
qemu-img resize test.qcow2 5G     #test.qcow2设置为5G硬盘大小
```

raw磁盘格式转qcow2磁盘格式

```shell
qemu-img convert -f raw -O qcow2 oldfile.raw newfile.qcow2 -c 压缩
```

转换之后需要使用转换后的硬盘，需要更改配置文件

```shell
virsh edit centos7
<driver name='qemu' type='qcow2'/>
<source file='/opt/oldfile.qcow2'/>
```

#### 3.2 virsh快照管理常用命令

创建快照

```shell
virsh snapshot-create-as centos7 --name snapshot_name
```

查看快照

```shell
virsh snapshot-list centos7
```

还原快照

```shell
virsh snapshot-revert centos7 --snapshotname snapshot_name
```

删除快照

```shell
virsh snapshot-delete centos7 --snapshotname snapshot_name
```

**raw不支持做快照，qcow2支持快照，并且快照就保存在qcow2的磁盘文件中**

#### 3.3 kvm虚拟机克隆

##### 3.3.1 完整克隆

自动克隆

```shell
virt-clone --auto-clone -o oldfile -n newfile (完整克隆) 
```

手动克隆

```shell
qemu-img convert -f qcow2 -O qcow2 -c old_disk.qcow2 new_disk.qcow2   #克隆磁盘
virsh dumpxml new.xml >old.xml     #克隆配置文件
vim new.xml
#修改虚拟机的名字
#删除虚拟机uuid
#删除mac地址mac add
#修改磁盘路径disk
virsh define new.xml 
```

##### 3.3.2 链接克隆

```shell
qemu-img  create  -f qcow2  -b  old.qcow2   new.qcow2  #生成链接磁盘
virsh dumpxml old.xml >new.xml
vim new02.xml
#修改虚拟机的名字
#删除虚拟机uuid
#删除mac地址mac add
#修改磁盘路径disk
virsh define new.xml 
```

#### 3.4 kmv虚拟机桥接网络

默认的虚拟机网络是NAT模式，网段192.168.122.0/24

创建桥接网卡

```shell
#创建桥接网卡
virsh iface-bridge eth0 br0      #使用eth0网卡建立br0桥接网卡
#取消桥接网卡
virsh iface-unbridge br0
```

新建虚拟机使用桥接模式

```shell
#默认NAT模式
virt-install --virt-type kvm --os-type=linux --os-variant rhel7 --name web04 --memory 1024 --vcpus 1 --disk /opt/web04.qcow2 --boot hd --network network=default --graphics vnc,listen=0.0.0.0 --noautoconsole

#桥接模式
virt-install --virt-type kvm --os-type=linux --os-variant rhel7 --name web04 --memory 1024 --vcpus 1 --disk /data/web04.qcow2 --boot hd --network bridge=br0 --graphics vnc,listen=0.0.0.0 --noautoconsole
```

修改虚拟机网络模式

```shell
virsh edit centos7
#删除uuid
#删除mac地址
  <interface type='bridge'>      #nat类型填network，桥接类型填bridge
      <mac address='52:54:00:c6:3e:de'/>      #删除
      <source bridge='br0'/>     #nat类型是network='虚拟机网卡'，桥接类型是bridge='桥接网卡'
      <model type='virtio'/>     #不用改
      <address type='pci' domain='0x0000' bus='0x00' slot='0x03' function='0x0'/>  #不用改
  </interface>
```

#### 3.5 kvm虚拟机迁移

迁移磁盘文件和配置文件

```shell
scp -rp root@192.168.3.128:/opt/\{centos7.qcwo2,centos7.xml\} /opt
#载入配置文件
define centos7.xml
virsh start centos7
```

