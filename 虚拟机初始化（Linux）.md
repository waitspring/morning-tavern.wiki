<div align="center">
<h1 align="center">虚拟机初始化</h1>

![environment](https://img.shields.io/badge/Environment-Aliyun.com-F26B1F)
![version](https://img.shields.io/badge/Linux_OS-CentOS_7.*-CB1B45)

</div>

> 阿里云，华为云，腾讯云在内的公有云服务，其自带镜像的操作系统都以最小化模式安装，使用起来存在诸多不便  
> 我使用这篇文档，记录最小化模式安装操作系统后的调优步骤，构造更好的环境适用性，满足等保三级标准  

**一、更新大陆地区的 YUM 源**

<table>
  <tr><td width="400">清华大学</td><td width="600">https://mirrors.tuna.tsinghua.edu.cn/</td></tr>
  <tr><td width="400">南京大学</td><td width="600">https://mirrors.nju.edu.cn/</td></tr>
  <tr><td width="400">中国科学技术大学</td><td width="600">https://mirrors.ustc.edu.cn/</td></tr>
  <tr><td width="400">华为云</td><td width="600">https://mirrors.huaweicloud.com/</td></tr>
  <tr><td width="400">腾讯云</td><td width="600">https://mirrors.cloud.tencent.com/</td></tr>
  <tr><td width="400">阿里云</td><td width="600">https://mirrors.aliyun.com/</td></tr>
</table>

我们使用南京大学提供的 YUM 源为对象，一键式更新虚拟机的 YUM 源：

```bash
sed -i -r '/enabled/s/^(.*enabled)(.*)$/enabled=0/g' /etc/yum.repos.d/*.repo
cat > /etc/yum.repos.d/host.repo << EOF
[os]
name     = os
gpgcheck = 0
enabled  = 1
baseurl  = https://mirrors.nju.edu.cn/centos/7/os/x86_64/

[extras]
name     = extras
gpgcheck = 0
enabled  = 1
baseurl  = https://mirrors.nju.edu.cn/centos/7/extras/x86_64/

[epel]
name     = epel
gpgcheck = 0
enabled  = 1
baseurl  = https://mirrors.nju.edu.cn/epel/7/x86_64/
EOF
yum clean all
yum makecache
yum repolist all
```

**二、使用 YUM 源安装必要的软件包**

<table>
  <tr><td width="400">bash-completion.noarch</td><td width="600">Programmable completion for Bash</td></tr>
  <tr><td width="400">bash-completion-extras.noarch</td><td width="600">Additional programmable completions for Bash</td></tr>
  <tr><td width="400">bind-utils.x86_64</td><td width="600">Utilities for querying DNS name servers</td></tr>
  <tr><td width="400">chrony.x86_64</td><td width="600">An NTP client/server</td></tr>
  <tr><td width="400">dos2unix.x86_64</td><td width="600">Text file format converters</td></tr>
  <tr><td width="400">figlet.x86_64</td><td width="600">A program for making large letters out of ordinary text</td></tr>
  <tr><td width="400">gcc.x86_64</td><td width="600">C support for GCC</td></tr>
  <tr><td width="400">gcc-c++.x86_64</td><td width="600">C++ support for GCC</td></tr>
  <tr><td width="400">htop.x86_64</td><td width="600">Interactive process viewer</td></tr>
  <tr><td width="400">java-1.8.0-openjdk.x86_64</td><td width="600">OpenJDK 8 Runtime Environment</td></tr>
  <tr><td width="400">java-1.8.0-openjdk-devel.x86_64</td><td width="600">OpenJDK 8 Development Environment</td></tr>
  <tr><td width="400">libaio.x86_64</td><td width="600">Linux-native asynchronous I/O access library</td></tr>
  <tr><td width="400">libaio-devel.x86_64</td><td width="600">Development files for Linux-native asynchronous I/O access</td></tr>
  <tr><td width="400">lrzsz.x86_64</td><td width="600">The lrz and lsz modem communications programs</td></tr>
  <tr><td width="400">nmap.x86_64</td><td width="600">Network exploration tool and security scanner</td></tr>
  <tr><td width="400">nmap-ncat.x86_64</td><td width="600">Nmap's Netcat replacement</td></tr>
  <tr><td width="400">procps-ng.x86_64</td><td width="600">System and process monitoring utilities</td></tr>
  <tr><td width="400">psmisc.x86_64</td><td width="600">Utilities for managing processes on your system</td></tr>
  <tr><td width="400">telnet.x86_64</td><td width="600">The client program for the Telnet remote login protocol</td></tr>
  <tr><td width="400">tree.x86_64</td><td width="600">File system tree viewer</td></tr>
  <tr><td width="400">unzip.x86_64</td><td width="600">A utility for unpacking zip files</td></tr>
  <tr><td width="400">wget.x86_64</td><td width="600">A utility for retrieving files using the HTTP or FTP protocols</td></tr>
  <tr><td width="400">xorg-x11-apps.x86_64</td><td width="600">X.Org X11 applications</td></tr>
  <tr><td width="400">xorg-x11-xauth.x86_64</td><td width="600">X.Org X11 X authority utilities</td></tr>
</table>

```bash
yum install -y bash-completion.noarch \
               bash-completion-extras.noarch \
               bind-utils.x86_64 \
               chrony.x86_64 \
               dos2unix.x86_64 \
               figlet.x86_64 \
               gcc.x86_64 \
               gcc-c++.x86_64 \
               htop.x86_64 \
               java-1.8.0-openjdk.x86_64 \
               java-1.8.0-openjdk-devel.x86_64 \
               libaio.x86_64 \
               libaio-devel.x86_64 \
               lrzsz.x86_64 \
               nmap.x86_64 \
               nmap-ncat.x86_64 \
               procps-ng.x86_64 \
               psmisc.x86_64 \
               python2-pip.noarch \
               telnet.x86_64 \
               tree.x86_64 \
               unzip.x86_64 \
               wget.x86_64 \
               xorg-x11-apps.x86_64 \
               xorg-x11-xauth.x86_64
```

**三、更新大陆地区的 PIP 源**

<table>
  <tr><td width="400">清华大学</td><td width="600">https://pypi.tuna.tsinghua.edu.cn/simple/</td></tr>
  <tr><td width="400">豆瓣网</td><td width="600">https://pypi.doubanio.com/simple/</td></tr>
  <tr><td width="400">阿里云</td><td width="600">https://mirrors.aliyun.com/pypi/simple/</td></tr>
</table>

我们使用清华大学提供的 PIP 源为对象，一键式更新虚拟机的 PIP 源：

```bash
mkdir -p ~root/.pip
cat > ~root/.pip/pip.conf << EOF
[global]
index-url = https://pypi.tuna.tsinghua.edu.cn/simple/
[install]
trusted-host = pypi.tuna.tsinghua.edu.cn
EOF
python -m pip install --upgrade pip==20.2.4
python -m pip install --upgrade pip
```

**四、优化终端环境**

配置虚拟终端的命令行提示符，其相应工作模式如下：

+ username@hostname:~$ common user
+ [env][username@hostname ~]# supper user

```bash
cat > /etc/profile.d/ps1.sh << EOF
#!/bin/bash
export PS1='\u@\h:\[\033[31m\]\w\[\033[0m\]$ '
EOF
cat >> ~root/.bash_profile << EOF
PS1='\[\033[31;1m\][PROD]\[\033[0m\][\u@\h \[\033[31m\]\w\[\033[0m\]]# '
EOF
```

**五、内核与服务调优**

内核调优：

+ 解除文件句柄的阈值限制
+ 解除网络句柄的阈值限制

```bash
cat >> /etc/security/limits.conf << EOF
* soft nproc  65535
* hard nproc  65535
* soft nofile 65535
* hard nofile 65535
* soft stack  65535
* hard stack  65535
* soft core   -1
* hard core   -1
* soft rss    -1
* hard rss    -1
EOF
cat >> /etc/sysctl.conf << EOF
fs.file-max = 65535
net.nf_conntrack_max = 65535
EOF
modprobe ip_conntrack
sysctl -p
```

**六、优化用户会话的服务体验**

准备 OpenSSH 服务的欢迎文案：

```bash
figlet -f script "Hello  Developer" > /etc/motd
```

可以到 [`figlet`](http://www.figlet.org/examples.html) 工具的示例页面查看不同的字体效果，亦可直接执行下述命令：

```bash
showfigfonts
```

关闭 OpenSSH 服务的指纹校验特性：

```bash
echo -e "\tStrictHostKeyChecking no" >> /etc/ssh/ssh_config
systemctl restart sshd.service
```

配置 OpenSSH 服务的 X11 图形化通道：

```bash
sed -i -r '/X11Forwarding/s/^(.*X11Forwarding)(.*)$/\1 yes/g' /etc/ssh/sshd_config
sed -i -r '/X11Forwarding/s/^(.*)(X11Forwarding.*)$/\2/g' /etc/ssh/sshd_config
systemctl restart sshd.service
```

**七、构建可靠的用户体系**

构建可靠的用户体系的要点如下：

  1. 用户隶属于相同群组，以便进一步构建共享工作目录
  2. 共享目录主要有业务软件部署目录（_application_），业务日志存储目录（_applog_），中间件部署目录（_middleware_）
  3. 允许部分用户能够免密借权

```bash
# 创建业务进程使用的用户体系
groupadd season
echo -e "spring\nsummer\nautumn\nwinter" | xargs -i useradd -g season {}

# 创建业务进程使用的共享目录
mkdir -p /opt/{application,applog,middleware}
chown -R :season /opt/{application,applog,middleware}
chmod -R 3775 /opt/{application,applog,middleware}

# 取消用户的借权验证
sed -i -r '/%wheel/a\%season  ALL=(ALL)  NOPASSWD: ALL' /etc/sudoers
sed -i -r 's/^(Defaults.*requiretty)$/#\1/g' /etc/sudoers
```

**八、连接可靠的时钟服务**

<table>
  <tr><td width="400">中国科学院国家授时中心</td><td width="600">ntp.ntsc.ac.cn</td></tr>
  <tr><td width="400">中国科学技术大学</td><td width="600">time.ustc.edu.cn</td></tr>
  <tr><td width="400">清华大学</td><td width="600">ntp.tuna.tsinghua.edu.cn</td></tr>
  <tr><td width="400">南京大学</td><td width="600">ntp.nju.edu.cn</td></tr>
</table>

```bash
sed -i -r '/^server/s/^(.+)$/#\1/g' /etc/chrony.conf
cat >> /etc/chrony.conf << EOF
server ntp.ntsc.ac.cn iburst
EOF
timedatectl set-timezone "Asia/Shanghai"
timedatectl set-ntp True
mkdir -p /var/run/chrony
systemctl enable chronyd.service
systemctl restart chronyd.service
chronyc sources -v
```
