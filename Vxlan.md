继配置完成隧道，继续

AS 100
BD 5000
VNI 10
VTEP 1.1.1.1  head-end peer-list 2.2.2.2 4.4.4.4
NVE 1.1.1.1

三层网关：
1、概念
如果是同网段通信的话，可以直接走bridge-domain内部同网段通信，只过VNE套一个头端复制即可，不经过网关“VBDIF”
如果不同网段通信，想要查表，查到后选择对应桥接域后，走三层网关再通信

2、集中网关于分布式网关
区别在于，分布式网关在leaf上配置，为anycast网关，源目leaf的BD和VNI以及VBDIF保持一致即可
而集中式网关，配置在spine上，虽然多了一跳，但是不需要多加地址再在VBDIF里，方便管理

3、配置网关
3.1、配置与EVPN实例交互路由的VPN实例
ip vpn-instance vxlan-gw
vxlan vni 10
vtep-scr 1.1.1.1
ipv-family
route-distinguisher 100:5000
##写法 A：【最常用、最规范】 自治系统号(AS):用户自定义数字
##写法 A：【最常用、最规范】 自治系统号(AS):用户自定义数字
vpn-target 100:5000 both evpn          #(不一样各写一个import和export)

3.2、配置三层网关绑定VPN实例，使能分布式网关功能并配置发布主机路由功能
int vbdif 5000        #填写BDid，这是给跨网段地址做网关用的，先找BD，再找网关
ip binding vpn-instance vxlan-gw
ip add 192.168.1.1 24 
ip add 10.0.1.1 24
mac-address xxxxxxxx            #主从网关的情况需要配置
vxlan anycast-gateway enable
arp collect host enable
rp direct-route enable [ route-policy route-policy-name ]

3.3、配置VXLAN网关之间发布的路由类型（如果在组网中部署路由反射器，则仅需配置VXLAN网关与路由反射器之间发布的路由类型）
<img width="1352" height="692" alt="image" src="https://github.com/user-attachments/assets/2c3fb51f-2efa-48f6-94b4-91e954cd0546" />





