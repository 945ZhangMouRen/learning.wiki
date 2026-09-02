# 1、概念
git+jenkins+docker+k8s

## 1.1、git
### 1.1.1、准备包
git-core、git、git-web等包  
git --version、rpm -qa | grep git    #查询是否存在包  

### 1.1.2、使用
useradd git  
passwd git  
mkdir /git-zhang/  
cd /git-zhang/  
git init --bare shell.git       ##写--bare就是一个裸库，不易引发冲突  
chown -R git:git shell.git/  
su -git  
ssh-keygen -t  
cd .ssh/  
cp id_rsa.pub authorized_keys         ##免密码登录  
vim authorized_keys  
logout  

### 1.1.3、测试
从另一台服务器上，看能不能把git服务器上的库克隆下来（两台都得有git）  
ssh-keygen                        ##其他服务器生成自己的ssh密钥  
ssh-copy-id git@xx.xx.xx.xx       ##然后发送给主机的git用户（就是git主库）  
git clone git@xx.xx.xx.xx:/git-zhang/shell.git       ##其他服务器，需要先把git主库初始化的裸库克隆过来之后，再开始写东西  
vim test.sh  
git add test.sh           ##放入暂存区域  
git config --global user.email "you@example.com"          ##有需求写，无需求过。邮箱随便写也无所谓，只是一个提交信息登记罢了  
git config --global user.name "your name"                 ##有需求写，无需求过。  
git commit -m "just to describe sth"                      ##由暂存区域，提交到待推送如仓库区域  
git push origin master                                    ##推送到仓库，origin为主git地址，master为主分支  

### 1.1.4、git知识点
**工作流程**
首先所有的设备，都得先安装了git    <br>
然后，先在一台主设备，初始化一个 bare裸库   <br>
接着，任意一个工作区（不能是bare裸库），都需要先clone一份裸库，然后在克隆的这个库里工作   <br>
最后，在工作区，写完之后，提交再推送至裸库  <br>
于是，任意的其他工作区，均可以通过clone，来获取你推送的内容了   <br>

**基本概念**<br>
工作区：就是正常目录<br>
暂存区：即为 `/bare裸库/.git/index` ，add添加的就是暂存区域<br>
版本库：`/bare裸库/.git/`，从bare裸库克隆过来的<br>

**git配置**<br>
一般会在你的`.git/config`下<br>
自行查找资料即可<br>

## 1.2、gitlab

### 1.2.1、部署

依旧关闭selinux  
systemctl status selinux  
getenforce                        ##都需要disable  
yum install -y curl openssh-server openssh-clients postfix cronie python3-policycoreutils  
curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.rpm.sh | sudo bash           ##添加gitlab镜像源  






































