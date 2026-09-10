# 1、自动化场景分类场景介绍

1、操作系统批评预备自动化：PXE、kikstar

2、配置自动化：例如ansible

3、监控自动化

3.1、系统域应用监控：zabbix、普罗米修斯

3.2、日志监控：PLG、ELK

4、代码持续集成 与 代码持续发布自动化：git、gitlab、jenkins、docker

# 2、配置自动化产品

## 2.1、常见产品

ansible：开箱即用，使用ssh协议

salt stack：需要配合agent端就行使用（就是由服务端发送指令给目标主机的Agent，然后目标主机Agent再给服务器执行指令）

puppet：更是老资历，也要配合agent

## 2.2、Ansible

无主无从架构，开箱即用，用完即走

### 2.2.1、下发流程

ansible内置许多模块，用来对主机进行相应的操作：如hostnamectl等等模块

分为主机与ansible端，ansible端包含：模块、主机清单、ssh、playbook

1、准备控制端 (Ansible 主机)

2、配置清单 (Inventory)  -->  写明要控哪些服务器 (如: [web_servers])

3、建立连接 (SSH)       -->  免密登录或带密码登录被控端   

4、执行操作 (2种方式)   

方式 A: Ad-hoc (临时命令) -> 用各种【模块】打游击 (如改密码)

方式 B: 【Playbook 剧本】 -> 按顺序自动执行一整套复杂任务

### 2.2.2、安装

找一个ansible controller节点，即为操作机，其他节点可直接通过ssh连接即可

yum install epel-release -y

yum install ansible -y

rpm -qa | grep ansible

### 2.2.3、主机清单 

vim /etc/ansible/hosts

- 直接写入主机的ip地址或者域名（前提有dns）：如 `192.168.1.1`

- 写入分组方便管理，如：

    [myhost-group]

    192.168.1.1

    171.61.2.2

- 批量地址，闭区间，如：

    192.168.1.[1:5]

    192.168.2.[7:15]

![](22222.assets/image-20260909194041958.png)

### 2.2.4、模块

#### 2.2.4.1、ping模块

- 实现多主机免密码登录

    ssh-keygen -t rsa -f /root/.ssh/id_rsa -N ''         

    ##rsa加密的私钥`id_rsa`，生成后放到对应文件夹下，再生成一个同名的公钥`id_rsa.pub`，密码为空

- 目标主机同步密钥

    ssh-copy-id 目标ip地址

- 定义主机清单`见2.2.3章`；然后使用模块下发命令

    ansible my-host-2 -m ping

    ##`ansible 主机清单地址或分组 -m 模块 -a 参数`

#### 2.2.4.2、cron模块

ansible my-host-2 -m cron -a 'name="test corn1" job="ntpdate time1.aliyun.com" minute=0 hour=*/1'

##`name="test cron1"`（任务的注释/名字）；

##job="ntpdate time1.aliyun.com"（要执行的命令）；

##`minute=0` 和 `hour=*/1`（时间策略）

#### 2.2.4.3、copy模块

ansible my-host-2 -m copy -a "src=/etc/hosts dest-/etc/hosts"

###  

### 2.2.5、playbook

#### 2.2.5.1、概念

把一连串复杂的、有先后顺序的任务写进一个 **YAML 格式** 的文件（剧本）里，让 Ansible 像导演一样按步骤自动执行。适合用于复杂的系统部署和日常维护。

严格遵循yaml格式：只能使用空格进行缩进；冒号后必须跟一个空格；短横线后必须跟一个空格。

- ---  ：表示yaml文件的开始
- -：表示一个Play的开始
- hosts：表示分组，如2.2.3章节
- become：是否需要提权为root
- vars：宣告其子集下的各种变量，也可以说就是写个映射而已，例如：`port123：8080`
- tasks：任务列表的宣告，就是说这个tasks里的步骤是怎么按步骤进行的
- names：首先是tasks子集下的`name`为任务名称，随便写；模块子集下的`name`为弄块的参数
- apt、service，等等：模块名称
- status：present：确保安装，如果安装了就跳过

#### 2.2.5.2、实例

写好剧本后，在控制端使用 `ansible-playbook web.yml --check` 命令可以进行**语法检查和预运行（不真正修改服务器）**。

实例一：

```
# 剧本示例：deploy.yml
- hosts: webservers
  become: yes              # 切换 root 权限
  tasks:
    - name: 1. 安装 Nginx   # 第一步
      apt: name=nginx state=present
    - name: 2. 启动服务     # 第二步
      service: name=nginx state=started
```

实例二：

```
---
- name: 批量创建用户剧本
  hosts: all
  become: yes

  vars:                           # 新增“变量”字段
    user_name: "ops_admin"        # 定义一个叫 user_name 的变量
    secure_pass: "$6$rounds=..."  # 复杂的加密密码串

  tasks:
    - name: 创建运维用户
      user:                       # 调用 user 用户管理模块
        name: "{{ user_name }}"    # 引用上面定义的变量（注意：引用变量时外面要加双引号）
        password: "{{ secure_pass }}"
        shell: /bin/bash
```

























