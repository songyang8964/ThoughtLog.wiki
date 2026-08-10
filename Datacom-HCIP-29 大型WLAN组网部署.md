# Datacom-HCIP-29 大型WLAN组网部署

目录

- [大型WLAN组网概述](#大型wlan组网概述)
  - [大型WLAN组网的应用](#大型wlan组网的应用)
  - [大型WLAN组网特点](#大型wlan组网特点)
  - [华为大型WLAN方案功能](#华为大型wlan方案功能)
  - [WLAN网络解决方案](#wlan网络解决方案)
  - [大型WLAN网络关键技术](#大型wlan网络关键技术)
- [VLAN Pool](#vlan-pool)
  - [VLAN Pool 概念](#vlan-pool-概念)
  - [VLAN Pool分配VLAN的算法](#vlan-pool分配vlan的算法)
  - [分配VLAN流程](#分配vlan流程)
  - [VLAN Pool应用示例](#vlan-pool应用示例)
  - [配置介绍](#配置介绍)
  - [配置案例](#配置案例)
- [DHCP技术](#dhcp技术)
  - [DHCP中继](#dhcp中继)
  - [配置介绍](#配置介绍-1)
  - [配置案例](#配置案例-1)
  - [WLAN三层组网AC发现机制](#wlan三层组网ac发现机制)
  - [配置介绍](#配置介绍-2)
- [漫游技术](#漫游技术)
  - [WLAN漫游概述](#wlan漫游概述)
  - [WLAN漫游的相关术语](#wlan漫游的相关术语)
  - [LAN漫游类型](#lan漫游类型)
  - [WLAN漫游流量转发模型](#wlan漫游流量转发模型)
  - [AC间二层漫游 - 直接转发](#ac间二层漫游---直接转发)
  - [AC间三层漫游 - 隧道转发](#ac间三层漫游---隧道转发)
  - [AC间三层漫游 - 直接转发（HAP为家乡代理）](#ac间三层漫游---直接转发hap为家乡代理)
  - [AC间三层漫游 - 直接转发（HAC为家乡代理）](#ac间三层漫游---直接转发hac为家乡代理)
  - [AC间漫游配置介绍](#ac间漫游配置介绍)
  - [配置案例](#配置案例-2)
- [高可靠性技术](#高可靠性技术)
  - [AC高可靠性概述](#ac高可靠性概述)
  - [VRRP双机热备](#vrrp双机热备)
    - [HSB相关概念](#hsb相关概念)
    - [HSB主备服务](#hsb主备服务)
    - [数据同步](#数据同步)
    - [VRRP双机热备配置流程](#vrrp双机热备配置流程)
    - [配置介绍](#配置介绍-3)
    - [配置案例](#配置案例-3)
  - [双链路双机热备](#双链路双机热备)
    - [主备协商&建立主链路](#主备协商建立主链路)
    - [建立备链路](#建立备链路)
    - [配置介绍](#配置介绍-4)
    - [配置案例](#配置案例-4)
  - [N+1备份](#n1备份)
    - [AC可靠性：N+1](#ac可靠性n1)
    - [N+1 备份—主备选择](#n1-备份主备选择)
  - [3 配置介绍](#3-配置介绍)
    - [配置案例](#配置案例-5)
    - [AC可靠性：小结](#ac可靠性小结)
- [准入控制技术](#准入控制技术)
  - [NAC概述](#nac概述)
  - [RADIUS概述](#radius概述)
  - [802.1X认证](#8021x认证)
  - [MAC认证](#mac认证)
  - [Portal认证](#portal认证)
  - [MAC优先的Portal认证](#mac优先的portal认证)
  - [三种认证方式比较](#三种认证方式比较)

  
目前，大多数企业办公环境同时使用有线和无线网络来支撑业务。办公区在提供有线网口的同时，也采用全Wi-Fi覆盖，办公环境更为开放和智能。未来，企业云桌面办公、智真会议、4K视频等大带宽业务将从有线网络迁移至无线网络，而VR/AR、虚拟助手、自动化工厂等新技术将直接基于无线网络部署。新的应用场景对企业WLAN的设计与规划提出更高的要求。  
本文介绍大型WLAN组网的典型应用、关键技术原理以及大型WLAN组网的配置。

# 大型WLAN组网概述

## 大型WLAN组网的应用

![](assets/datacom-hcip-29/image-001-7eaefb8576.png)

## 大型WLAN组网特点

![](assets/datacom-hcip-29/image-002-235bd166a4.png)

## 华为大型WLAN方案功能

![](assets/datacom-hcip-29/image-003-b73adf3c86.png)

## WLAN网络解决方案

![](assets/datacom-hcip-29/image-004-ef25a52b81.png)

## 大型WLAN网络关键技术

| 技术 | 作用 |
| --- | --- |
| VLAN Pool | 通过VLAN Pool把接入的用户分配到不同的VLAN，可以减少广播域，减少网络中的广播报文，提升网络性能。 |
| DHCP Option 43 & 52 | 当AC和AP间是三层组网时，AP通过发送广播请求报文的方式无法发现AC，这时需要通过DHCP服务器回应给AP的报文中携带的Option43字段（IPv4）或Option52（IPv6）来通告AC的IP地址。 |
| 漫游技术 | WLAN漫游是指STA在不同AP覆盖范围之间移动且保持用户业务不中断的行为。 |
| 高可靠性技术 | 为了保证WLAN业务的稳定运行，保证在主设备故障时业务能够顺利切换到备份设备的技术。 |
| 准入控制 | 准入控制技术是通过对接入网络的客户端和用户的认证来保证网络的安全，是一种“端到端”的安全技术。 |

# VLAN Pool

## VLAN Pool 概念

现有网络面临的挑战  
无线网络终端的移动性导致特定区域IP地址请求较多。  
通过情况下，一个SSID只能对应一个业务VLAN，如果通过扩大子网增加IP地址则会导致广播域扩大，大量的广播报文造成网络拥塞。  
VLAN Pool是一种把多个VLAN放在一个池中并提供分配算法的VLAN分配技术，又称为VLAN池。  
![](assets/datacom-hcip-29/image-005-0071653133.png)

## VLAN Pool分配VLAN的算法

顺序分配算法：把用户按上线顺序依次划分到不同的VLAN中。  
HASH分配算法：根据用户MAC地址HASH值分配VLAN。  
两种分配方式的比较：  
![](assets/datacom-hcip-29/image-006-f73a8b80e6.png)

## 分配VLAN流程

![](assets/datacom-hcip-29/image-007-c1522ea8f0.png)

1. 用户终端从某个VAP接入，判断VAP是否有判断VLAN Pool。
2. 如果该VAP对应的模板绑定了VLAN Pool，使用VLAN Pool的分配算法分配一个VLAN, VLAN Pool有顺序分配和hash分配两种分配算法。
3. 给终端分配一个VLAN。
4. 终端从VLAN Pool分配的VLAN上线。

## VLAN Pool应用示例

![](assets/datacom-hcip-29/image-008-8940bca8f2.png)

## 配置介绍

1. 创建VLAN Pool并进入VLAN Pool视图。  
   `[AC] vlan pool pool-name`
2. 将指定VLAN添加到VLAN Pool中。  
   `[AC-vlan-pool-pool-name] vlan { start-vlan [ to end-vlan ] } &<1-10>`
3. 配置VLAN Pool中的VLAN分配算法。  
   `[AC-vlan-pool-pool-name] assignment { even | hash }`
4. 配置VAP的业务VLAN。

```
[AC] wlan
[AC-wlan-view] vap-profile name profile-name
[AC-wlan-vap-prof-profile-name] service-vlan vlan-pool pool-name
```

## 配置案例

![](assets/datacom-hcip-29/image-009-14300d55bf.png)  
AC是STA的DHCP服务器，已开启DHCP功能；  
DHCP服务器地址包含两个网段，分别为10.1.2.0/24以及10.1.3.0/24；  
• ==DHCP客户机能够动态获取服务器分配的IP地址，IP地址池地址范  
围为10.1.2.0以及10.1.3.0网段地址，且网关地址为10.1.2.254,  
10.1.3.254。  
AC的VLAN Pool配置如下：

```
[AC] vlan pool STA
[AC-vlan-pool-STA] vlan 20 30
[AC-vlan-pool-STA] assignment hash
[AC-vlan-pool-STA] quit
```

```
[AC] wlan
[AC-wlan-view] vap-profile name huawei
[AC-wlan-vap-prof-huawei] service-vlan vlan-pool STA
Info: This operation may take a few seconds, please wait. Done. 
```

1. 在AC上查看所有VLAN pool下的简要配置信息：

```
<AC> display vlan pool all
--------------------------------------------------------------------------------
Name Assignment VLAN total
--------------------------------------------------------------------------------
STA hash 2
--------------------------------------------------------------------------------
Total: 2
```

2. 在AC上查看STA VLAN Pool下的详细配置信息：

```
<AC> display vlan pool name STA
--------------------------------------------------------------------------------
Name : STA
Total : 2
Assignment : hash
VLAN ID : 20 30
```

# DHCP技术

## DHCP中继

DHCP客户端使用IP广播来寻找同一网段上的DHCP服务器。当服务器和客户段处在不同网段，即被路由器分割开来时，路由器是不会转发这样的广播包。  
DHCP中继能够跨网段“透传”DHCP报文，使得一个DHCP服务器同时为多个网段服务成为可能。  
![](assets/datacom-hcip-29/image-010-d2a9ab0a48.png)

## 配置介绍

1. 使能接口的DHCP中继功能  
   `[Huawei-GigabitEthernet0/0/0]dhcp select relay`
2. 在接口视图下配置DHCP服务器的IP地址  
   `[Huawei-GigabitEthernet0/0/0]dhcp relay server-ip ip-address`
3. 创建DHCP服务器组  
   `[Huawei]dhcp server group group-name`
4. 在DHCP服务器组中配置DHCP服务器成员  
   `[Huawei-dhcp-server-group-HW]dhcp-server ip-address [ ip-address-index ]`
5. 配置接口应用的DHCP服务器组  
   `[Huawei-GigabitEthernet0/0/0]dhcp relay server-select group-name`
6. 开启接口下的DHCP Client功能  
   `[Huawei-GigabitEthernet0/0/O]ip address dhcp-alloc`

## 配置案例

![](assets/datacom-hcip-29/image-011-e1cb1cfc09.png)  
WLAN的管理VLAN是VLAN 10，AP通过DHCP获取IP地址。  
在SW、AC和AR上配置基础互通参数。  
SW和AC的配置如下：

```
[SW] vlan 10
[SW-vlan10] quit
[SW] interface GigabitEthernet 0/0/1
[SW-GigabitEthernet0/0/1] port link-type access
[SW-GigabitEthernet0/0/1] port default vlan 10
[SW-GigabitEthernet0/0/1] quit
[SW] interface GigabitEthernet 0/0/2
[SW-GigabitEthernet0/0/2] port link-type trunk
[SW-GigabitEthernet0/0/2] port trunk allow-pass vlan 10
[SW-GigabitEthernet0/0/2] quit
[SW] interface Vlanif 10
[SW-Vlanif10] ip address 10.1.1.1 24
```

```
[AC] vlan batch 10 20
[AC] interface GigabitEthernet 0/0/1
[AC-GigabitEthernet0/0/1] port link-type trunk
[AC-GigabitEthernet0/0/1] port trunk allow-pass vlan 10
[AC-GigabitEthernet0/0/1] quit
[AC] interface GigabitEthernet 0/0/2
[AC-GigabitEthernet0/0/1] port link-type access
[AC-GigabitEthernet0/0/1] port default vlan 20
```

将AP、AC和AR分别配置为DHCP的客户端、DHCP中继以及DHCP服务器，已开启DHCP功能。  
AC上开启DHCP Relay功能，并且指定DHCP Server的IP地址为172.21.1.2。  
AC和AR的配置如下：

```
[AC] interface Vlanif 10
[AC-Vlanif10] ip address 10.1.1.2 24
[AC-Vlanif10] quit
[AC] interface Vlanif 20
[AC-Vlanif20] ip address 172.21.1.1 24
[AC-Vlanif20] quit
```

```
[AR] interface GigabitEthernet 0/0/1
[AR-GigabitEthernet0/0/1] ip address 172.21.1.2 24
[AR-GigabitEthernet0/0/1] quit
```

```
[AC] dhcp server group AP
[AC-dhcp-server-group-AP] dhcp-server 172.21.1.2
[AC-dhcp-server-group-AP] quit
[AC] interface Vlanif 10
[AC-Vlanif10] dhcp select relay
[AC-Vlanif10] dhcp relay server-select AP
[AC-Vlanif10] quit
```

在AR上创建地址池“AP”，地址范围为10.1.1.0/24，网关为10.1.1.2，并添加静态路由，确保AR能够访问到10.1.1.0网段。  
AR的配置如下：

```
[AR] ip pool AP
[AR-ip-pool-AP] network 10.1.1.0 mask 24
[AR-ip-pool-AP] gateway-list 10.1.1.2
[AR-ip-pool-AP] excluded-ip-address 10.1.1.1
[AR-ip-pool-AP] quit
[AR] interface GigabitEthernet 0/0/1
[AR-GigabitEthernet0/0/1] dhcp select global
[AR-GigabitEthernet0/0/1] quit
[AR] ip route-static 10.1.1.0 255.255.255.0 172.21.1.1
```

在AR上查看DHCP地址池分配情况

```
[AR] display ip pool name AP used
……
Network section :
 ----------------------------------------------------------------------
 Index IP MAC Lease Status
 ----------------------------------------------------------------------
 253 10.1.1.254 00e0-fcca-1150 2181 Used
 ----------------------------------------------------------------------
[AR]
```

从上图可以看到DHCP服务器已分配IP地址给AP。  
在AC上查看DHCP Relay信息：

```
<AC> display dhcp relay all
DHCP relay agent running information of interface Vlanif10 :
Server group name : AP
Gateway address in use : 10.1.1.2
```

## WLAN三层组网AC发现机制

当AC和AP间是三层组网时，AP通过发送广播请求报文的方式无法发现AC，这时需要通过DHCP服务器回应给AP的报文中携带的Option43字段（IPv4）或Option52（IPv6）来通告AC的IP地址。  
![](assets/datacom-hcip-29/image-012-a99fb8d01d.png)

## 配置介绍

1. 通过AC地址的16进制格式配置AC地址。  
   `[AC-ip-pool-AP] option 43 sub-option 1 hex hex-string`
2. 通过AC的IP地址直接配置。  
   `[AC-ip-pool-AP] option 43 sub-option 2 ip-address ip-address`
3. 通过AC地址的ASCII格式配置。  
   `[AC-ip-pool-AP] option 43 sub-option 3 ascii ascii-string`  
   ![](assets/datacom-hcip-29/image-013-304c012da2.png)  
   WLAN的管理VLAN是VLAN 10，AP通过DHCP获取IP地址。  
   SW、AC以及AR的基础配置及DHCP Relay配置均已完成，AP能够正常获取到IP地址10.1.1.254，AC的IP地址为100.100.100.100。  
   在AR上创建地址池“AP”，地址范围为10.1.1.0/24，网关为10.1.1.2，并添加静态路由，确保AR能够访问到10.1.1.0网段。  
   AR和AC配置如下：

```
[AR] ip pool AP
[AR-ip-pool-ap] option 43 sub-option 3 ascii 100.100.100.100
[AR-ip-pool-ap] quit
```

```
[AC] interface LoopBack 0
[AC-LoopBack0] ip address 100.100.100.100 32
[AC-LoopBack0] quit
[AC] capwap source interface LoopBack 0
```

在AR上查看DHCP地址池的配置情况：

```
[AR] display ip pool name AP
Pool-name : AP
 Pool-No : 0
 Lease : 1 Days 0 Hours 0 Minutes
 Option-code : 43
 Option-subcode : 3
 Option-type : ascii
 Option-value : 100.100.100.100
……
 Position : Local Status : Unlocked
 Gateway-0 : 10.1.1.2
 Mask : 255.255.255.0
……
```

从上图可以看到option字段已经成功配置  
在AC上查看AP能否正常发现AP。

```
[AC] display ap unauthorized record
Unauthorized AP record:
Total number: 1
-----------------------------------------------------------------------------
AP type: AP4030TN
AP SN: 210235448310C92A877C
AP MAC address: 00e0-fcca-1150
AP IP address: 10.1.1.254
Record time: 2020-06-18 11:51:34
------------------------------------------------------------------------------
[AC]
```

从上图可以看到AP已经成功发现AC，在AC上可以随时将AP添加到AC上。

# 漫游技术

## WLAN漫游概述

![](assets/datacom-hcip-29/image-014-1c1fb24427.png)  
WLAN漫游是指STA在不同AP覆盖范围之间移动且保持用户业务不中断的行为。  
实现WLAN漫游的两个AP必须使用相同的SSID和安全模板（安全模板名称可以不同，但是安全模板下的配置必须相同），认证模板的认证方式和认证参数也要配置相同。  
WLAN漫游策略主要解决以下问题：  
避免漫游过程中的认证时间过长导致丢包甚至业务中断。  
保证用户授权信息不变。  
保证用户IP地址不变。

## WLAN漫游的相关术语

![](assets/datacom-hcip-29/image-015-3053d1cd9a.png)

## LAN漫游类型

![](assets/datacom-hcip-29/image-016-b47f19b0c9.png)

## WLAN漫游流量转发模型

根据WLAN数据转发类型以及跨三层与否，可将漫游流量转发模型划分为四种：

| 转发模型 | 特点 |
| --- | --- |
| 二层漫游直接转发 | 由于二层漫游后STA仍然在原来的子网中，所以FAP/FAC对二层漫游用户的流量转发和平台新上线的用户没有区别，直接在FAP/FAC本地的网络转发，不需要通过隧道转发回家乡代理中转。 |
| 二层漫游隧道转发 | 由于二层漫游后STA仍然在原来的子网中，所以FAP/FAC对二层漫游用户的流量转发和平台新上线的用户没有区别，直接在FAP/FAC本地的网络转发，不需要通过隧道转发回家乡代理中转。 |
| 三层漫游直接转发 | HAP和HAC之间的业务报文不通过CAPWAP隧道封装，无法判定HAP和HAC是否在同一个子网内，此时设备默认报文需返回到HAP进行中转。 |
| 三层漫游隧道转发 | HAP和HAC之间的业务报文通过CAPWAP隧道封装，此时可以将HAP和HAC看作在同一个子网内，所以报文无需返回HAP，可直接通过HAC中转到上层网络。 |

## AC间二层漫游 - 直接转发

![](assets/datacom-hcip-29/image-017-1efd2ecc13.png)  
漫游前：  
STA发送业务报文给HAP。  
HAP接收到业务报文后经由网关（交换机）发送给上层网络。  
漫游后：  
STA发送业务报文给FAP。  
FAP接收到业务报文后经由网关（交换机）发送给上层网络。

## AC间三层漫游 - 隧道转发

![](assets/datacom-hcip-29/image-018-fab91bd059.png)  
漫游前：

1. STA发送业务报文给HAP。
2. HAP接收到业务报文后通过CAPWAP隧道发送给HAC。
3. HAC直接将业务报文经过交换机发送给上层网络。  
   漫游后：
4. STA发送业务报文给FAP。
5. FAP接收到业务报文后通过CAPWAP隧道发送给FAC 。
6. FAC通过HAC和FAC之间的AC间隧道将业务报文转发给HAC。
7. HAC直接将业务报文经由交换机发送给上层网络。

## AC间三层漫游 - 直接转发（HAP为家乡代理）

![](assets/datacom-hcip-29/image-019-7a0e61e6cb.png)  
漫游前：

1. STA发送业务报文给HAP。
2. HAP接收到业务报文后直接将业务报文经过交换机发送给上层网络。  
   漫游后：
3. STA发送业务报文给FAP。
4. FAP接收到STA发送的业务报文并通过CAPWAP隧道发送给FAC。
5. FAC通过HAC和FAC之间的AC间隧道将业务报文转发给HAC。
6. HAC通过CAPWAP隧道将业务报文发送给HAP。
7. HAP直接将业务报文发送给上层网络。

## AC间三层漫游 - 直接转发（HAC为家乡代理）

![](assets/datacom-hcip-29/image-020-6745dc90b8.png)  
漫游前：

1. STA发送业务报文给HAP。
2. HAP接收到业务报文后直接将业务报文经过交换机发送给上层网络。  
   漫游后：
3. STA发送业务报文给FAP。
4. FAP接收到STA发送的业务报文并通过CAPWAP隧道发送给FAC。
5. FAC通过HAC和FAC之间的AC间隧道将业务报文转发给HAC。
6. HAC直接将业务报文发送给上层网络。

## AC间漫游配置介绍

1. 创建漫游组  
   `[AC-wlan-view] mobility-group name group-name`
2. 向漫游组中添加成员，此处添加的AC的IP地址为AC的源IP地址。  
   `[AC-mc-mg-group-name] member { ip-addressipv4-address | ipv6-address ipv6-address } [ description description ]`

## 配置案例

![](assets/datacom-hcip-29/image-021-6595a4b833.png)  
HAP与HAC，FAP与FAC之间的组网方式为三层组网。  
配置HAC和FAC形成漫游组，保证STA的业务流量正常。  
配置AC1和AC2的WLAN漫游功能：

```
[AC1-wlan-view] mobility-group name mobility
[AC1-mc-mg-mobility] member ip-address 10.1.201.100
[AC1-mc-mg-mobility] member ip-address 10.1.201.200
[AC1-mc-mg-mobility] quit
```

```
[AC2-wlan-view] mobility-group name mobility
[AC2-mc-mg-mobility] member ip-address 10.1.201.100
[AC2-mc-mg-mobility] member ip-address 10.1.201.200
[AC2-mc-mg-mobility] quit
```

STA漫游后在AC上查看STA的漫游轨迹：

```
<AC> display station roam-track sta-mac 28b2-bd35-4af3
Access SSID:huawei-guest1
Rx/Tx: Rx-Rate/Tx-Rate Mbps
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
L2/L3 AC IP AP name Radio ID BSSID TIME In Rx/Tx RSSI Out Rx/Tx RSSI
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
-- 10.1.201.100 ap1 1 cccc-8110-2250 2020/06/18 14:09:06 130/130 -44 130/130 -44
L3 10.1.201.200 ap2 1 cccc-8110-22b0 2020/06/18 14:12:24 130/6 -42 -/-
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Number of roam track: 1
```

# 高可靠性技术

## AC高可靠性概述

在WLAN组网中，为保证组网可靠性，常见的备份技术有：  
VRRP双机热备份（主备）  
双链路冷备份  
双链路热备份（主备&负载分担）  
N+1备份  
为了保证WLAN业务的稳定运行，热备份（Hot-Standby Backup）机制可以保证在主设备故障时业务能够不中断的顺利切换到备份设备。

## VRRP双机热备

![](assets/datacom-hcip-29/image-022-194e8f7384.png)  
两台AC组成一个VRRP组，主、备AC对AP始终显示为同一个虚拟IP地址，主AC通过Hot Standby（HSB）主备通道同步业务信息到备AC上。  
两台AC通过VRRP协议产生一台“虚拟AC”，缺省情况下，主AC担任虚拟AC的具体工作，当主AC故障时，备AC接替其工作。所有AP与“虚拟AC”建立CAPWAP隧道。  
AP只看到一个AC的存在，AC间的切换由VRRP决定。  
这种方式一般将主备AC部署在同一地理位置，和其他备份方式比较，其业务切换速度非常快。

### HSB相关概念

HSB（Hot Standby，热备份）是华为主备公共机制。  
主备服务（HSB service）：建立和维护主备通道，为各个主备业务模块提供通道通断事件和报文发送/接收接口。  
主备备份组（HSB group）：HSB备份组内部绑定HSB service，为各个主备业务模块提供数据备份通道。HSB备份组与一个VRRP实例绑定，借用VRRP机制协商出主备实例。同时，HSB备份组还负责通知各个业务模块处理批量备份、实时备份、主备切换等事件。

### HSB主备服务

HSB主备服务负责在两个互为备份的设备间建立主备备份通道，维护主备通道的链路状态，为其他业务提供报文的收发服务，并在备份链路发生故障时通知主备业务备份组进行相应的处理。  
HSB主备服务主要包括两个方面：  
建立主备备份通道  
维护主备通道的链路状态

### 数据同步

基于VRRP双机热备备份信息包括用户表项、CAPWAP链路信息以及AP表项等信息，备份的方式有实时备份，批量备份，定时备份。  
批量备份：主用设备会将已有的会话表项一次性同步到新加入的备份设备上，使主备AC信息对齐，这个过程称为批量备份。批量备份会在AC主备确立时进行触发。  
实时备份：主用设备在产生新表项或表项变化后会及时备份到备份设备上。  
定时同步：备用设备会每隔30分钟检查其已有的会话表项与主用设备是否一致，若不一致则将主用设备上的会话表项同步到备用设备。

### VRRP双机热备配置流程

![](assets/datacom-hcip-29/image-023-cdbd099c00.png)

1. 创建VRRP备份组并配置虚拟IP地址。
2. 创建HSB主备服务，建立HSB主备备份通道的IP地址和端口号。
3. 创建HSB备份组，配置HSB备份组绑定HSB主备服务、VRRP备份组、WLAN业务以及DHCP。
4. 使能HSB备份组，HSB备份组使能后，对HSB备份组的相关配置才会生效。
5. 检查VRRP热备份配置结果。

### 配置介绍

1. 在对应的接口视图下,创建VRRP备份组并配置虚拟IP地址。  
   `[AC-GigabitEthernet0/0/1] vrrp vrid virtual-router-id virtual-ip virtual-address`
2. 配置设备在VRRP备份组中的优先级,默认为100,主设备的优先级要大于备设备。  
   `[AC-GigabitEthernet0/0/1] vrrp vrid virtual-router-id priority priority-value`
3. 创建HSB主备服务并进入HSB主备服务视图。  
   `[AC] hsb-service service-index`
4. 配置建立HSB主备备份通道的IP地址和端口号。  
   `[AC-hsb-service-0] service-ip-port local-ip { local-ipv4-address | local-ipv6-address } peer-ip { peer-ipv4-address | peer-ipv6-address } local-data-port local-port peer-data-port peer-port`
5. 创建HSB备份组并进入HSB备份组视图。  
   `[AC] hsb-group group-index`
6. 配置HSB备份组绑定的HSB主备服务。  
   `[AC-hsb-group-0] bind-service service-index`
7. 配置HSB备份组绑定的VRRP备份组。  
   `[AC-hsb-group-0] track vrrp vrid virtual-router-id interface interface-type interface-number`
8. 配置WLAN业务绑定HSB备份组。  
   `[AC] hsb-service-type ap hsb-group group-index`
9. 配置DHCP业务绑定HSB备份组。  
   `[AC] hsb-service-type dhcp hsb-group group-index`
10. 配置准入控制用户绑定HSB备份组。  
    `[AC] hsb-service-type access-user hsb-group group-index`
11. 使能HSB备份组。  
    `[AC-hsb-group-O] hsb enable`  
    查看HSB备份组的信息。  
    `[AC] display hsb-group group-index`  
    查看HSB主备服务的信息。  
    `[AC] display hsb-service service-index`

### 配置案例

![](assets/datacom-hcip-29/image-024-1ebe64d4ba.png)  
AC1和AC2通过VLANIF10建立VRRP主备关系，VRRP的虚拟IP为 10.1.10.1，AC1为主设备，且优先级为120；  
AC的VRRP配置如下:

```
[AC1]interface Vlanif10
[AC1-Vlanif10]ip address 10.1.10.100 255.255.255.0
[AC1-Vlanif10]vrrp vrid 1 virtual-ip 10.1.10.1
[AC1-Vlanif10]vrrp vrid 1 priority 120
```

```
[AC2]interface Vlanif10
[AC2-Vlanif10]ip address 10.1.10.200 255.255.255.0
[AC2-Vlanif10]vrrp vrid 1 virtual-ip 10.1.10.1
```

使用HSB技术实现双机热备  
AC的HSB配置如下：

```
[AC1]hsb-service 0
[AC1-hsb-service-0]service-ip-port local-ip 10.1.10.100 peer-ip 10.1.10.200 local-dataport 10241 peer-data-port 10241
[AC1-hsb-service-0]quit
[AC1]hsb-group 0
[AC1-hsb-group-0]bind-service 0
[AC1-hsb-group-0]track vrrp vrid 1 interface Vlanif10
[AC1-hsb-group-0]quit
[AC1]hsb-service-type access-user hsb-group 0
[AC1]hsb-service-type dhcp hsb-group 0
[AC1]hsb-service-type ap hsb-group 0
[AC1]hsb-group 0
[AC1-hsb-group-0]hsb enable
```

在AC上查看主备服务的建立情况。

```
[AC1] display hsb-service 0
Hot Standby Service Information:
----------------------------------------------------------
 Local IP Address : 10.1.10.100
 Peer IP Address : 10.1.10.200
 Source Port : 10241
 Destination Port : 10241
 Keep Alive Times : 2
 Keep Alive Interval : 1
 Service State : Connected
 Service Batch Modules :
 Shared-key : -
----------------------------------------------------------
```

在AC上查看HSB备份组的运行情况。

```
[AC1] display hsb-group 0
Hot Standby Group Information:
----------------------------------------------------------
 HSB-group ID : 0
 Vrrp Group ID : 1
 Vrrp Interface : Vlanif10
 Service Index : 0
 Group Vrrp Status : Master
 Group Status : Active
 Group Backup Process : Realtime
 Peer Group Device Name : AirEngine 9700-M
 Peer Group Software Version : V200R019C00
 Group Backup Modules : Access-user
 DHCP
 AP
```

## 双链路双机热备

![](assets/datacom-hcip-29/image-025-fac58a272c.png)  
双链路双机热备场景下，业务直接绑定HSB备份服务，这样HSB对业务仅提供备份数据收发的功能，用户的主备状态由双链路机制进行维护。  
AP同时与主备AC之间分别建立CAPWAP隧道，AC间的业务信息通过HSB主备通道同步。  
当AP和主AC间链路断开，AP会通知备AC切换成主AC。

### 主备协商&建立主链路

![](assets/datacom-hcip-29/image-026-f2b174f936.png)  
AP与AC建立主链路，在Discovery阶段要优选出主AC。

1. 使能双链路备份功能后，AP开始发送Discovery Request报文。
2. AC收到Request报文后回应Discovery Response报文。
3. AP收集到主备AC回应的Discovery Response报文后，根据  
   AC的优先级、设备的负载情况以及AC的IP地址来选择主AC。
4. AP开始与优选出的主AC建立CAPWAP主链路。

### 建立备链路

![](assets/datacom-hcip-29/image-027-b55e2205e9.png)  
AP与AC建立备链路，为了避免业务配置重复下发导致错误，在AP和 主AC建立主隧道并且配置下发完成后，才启动备CAPWAP链路的建立。

1. 主AC下发配置到AP上；
2. AP 开始建立备用隧道 ， 向 备 AC 发送单播 CAPWAPDiscovery Request报文；
3. 备AC收到Request报文后，回应Response报文，在该报文中携带优选AC的IP地址、备选AC的IP地址、双链路特性开关、负载情况及其优先级。
4. AP收到备AC回应的Response报文后，获取到双链路特性开关为打开，并保存其优先级。

### 配置介绍

1. 配置备AC的IP地址。  
   `[AC-wlan-view] ac protect protect-ac { ip-address ip-address}`
2. 配置本AC的优先级,默认为0。  
   `[AC-wlan-view] ac protect priority priority`
3. 使能全局回切功能。  
   `[AC-wlan-view] undo ac protect restore disable`
4. 使能双链路备份功能。  
   `[AC-wlan-view] ac protect enable`
5. 重启AP,使双链路备份功能生效。  
   `[AC-wlan-view]_ap-reset { all | ap-name ap-name | ap-mac ap-mac | ap-id ap-id | ap-group ap-group | ap-type { type type-name | type-id type-id } }`
6. 创建HSB主备服务并进入HSB主备服务视图。  
   `[AC] hsb-service service-index`
7. 配置建立HSB主备备份通道的IP地址和端口号。  
   `[AC] service-ip-port local-ip { local-ipv4-address | local-ipv6-address } peer-ip { peer-ipv4-address | peer-ipv6-address } local-data-port local-port peer-data-port peer-port`
8. 配置WLAN业务绑定HSB备份组。  
   `[AC] hsb-service-type ap hsb-group group-index`
9. 配置DHCP业务绑定HSB备份组。  
   `[AC] hsb-service-type dhcp hsb-group group-index`
10. 配置准入控制用户绑定HSB备份组。  
    `[AC] hsb-service-type access-user hsb-service service-index`

### 配置案例

![](assets/datacom-hcip-29/image-028-3cb3e6500a.png)  
AC1和AC2配置双链路双机热备，AC1为主设备，优先级为1，AC2为备设备，优先级为2；  
使用HSB技术实现双机热备。  
AC1的配置如下：

```
[AC1] wlan
[AC1-wlan-view] ac protect enable
[AC1-wlan-view] ac protect protect-ac 10.1.10.200 priority 1
[AC1] hsb-service 0
[AC1-hsb-service-0] service-ip-port local-ip 10.1.10.100 peer-ip 10.1.10.200 local-dataport 10241 peer-data-port 10241
[AC1-hsb-service-0] quit
[AC1] hsb-service-type access-user hsb-group 0
[AC1] hsb-service-type dhcp hsb-group 0
[AC1] hsb-service-type ap hsb-group 0
```

AC2的配置如下

```
[AC2] wlan
[AC2-wlan-view] ac protect enable
[AC2-wlan-view] ac protect protect-ac 10.1.10.100 priority 2
[AC2] hsb-service 0
[AC2-hsb-service-0] service-ip-port local-ip 10.1.10.200 peer-ip 10.1.10.100 local-dataport 10241 peer-data-port 10241
[AC2-hsb-service-0] quit
[AC2] hsb-service-type access-user hsb-group 0
[AC2] hsb-service-type dhcp hsb-group 0
[AC2] hsb-service-type ap hsb-group 0
```

在AC上查看双链路备份的配置信息。

```
[AC1] display ac protect
------------------------------------------------------------
Protect state : enable
Protect AC IPv4 : 10.1.10.200
Protect AC IPv6 : -
Priority : 0
Protect restore : enable
... 
```

在AC上查看主备服务的建立情况。

```
[AC1] display hsb-service 0
Hot Standby Service Information:
----------------------------------------------------------
 Local IP Address : 10.1.10.100
 Peer IP Address : 10.1.10.200
 Source Port : 10241
 Destination Port : 10241
 Keep Alive Times : 5
 Keep Alive Interval : 3
 Service State : Connected
 Service Batch Modules : AP
 Access-user
 DHCP
……
```

## N+1备份

### AC可靠性：N+1

![](assets/datacom-hcip-29/image-029-edbcf2b04d.png)  
N+1备份是指在AC+FIT AP的网络架构中，使用一台AC作为备AC，为多台主AC提供备份服务的一种解决方案。  
网络正常情况下，AP只与各自所属的主AC建立CAPWAP链路。  
当主AC故障或主AC与AP间CAPWAP链路故障时，备AC替代主AC来管理AP，备AC与AP间建立CAPWAP链路，为AP提供业务服务。  
支持主备倒换，支持主备回切。

### N+1 备份—主备选择

![](assets/datacom-hcip-29/image-030-1b55dbbcb2.png)  
在Discovery阶段，AP发现AC后，要选择出最高优先级的AC作为主AC接入。  
AC上存在两种优先级：  
全局优先级：针对所有AP配置的AC优先级，默认为0，最大值为7，优先级取值越小，优先级越高。  
个性优先级：针对指定的单个AP或指定AP组中的AP配置的AC优先级，没有默认值。  
AC全局优先级<AP在AC上优先级。

## 3 配置介绍

1. 创建AP系统模板,并进入模板视图。  
   `[AC-wlan-view] ap-system-profile name profile-name`
2. 配置优选AC的IP地址。  
   `[AC-wlan-ap-system-prof-huawei] primary-access { ip-address ip-address | ipv6-address ipv6-address }`
3. 配置备选AC的IP地址  
   `[AC-wlan-ap-system-prof-huawei] backup-access { ip-address ip-address | ipv6-address ipv6-address }`
4. 在AP组中引用AP系统模板。  
   `[AC-wlan-ap-group-huawei] ap-system-profile profile-name`
5. 在AP中引用AP系统模板。  
   `[AC-wlan-ap-0] ap-system-profile profile-name`
6. 重启AP,使双链路备份功能生效。  
   `[AC-wlan-view] ap-reset { all | ap-name ap-name | ap-mac ap-mac | ap-id ap-id | ap-group ap-group | ap-type { type type-name | type-id type-id } }`
7. 使能全局回切功能  
   `[AC-wlan-view] undo ac protect restore disable`
8. 配置CAPWAP心跳检测的间隔时间以及次数。  
   `[AC] capwap echo { interval interval-value | times times-value }`
9. 使能N+1备份功能。  
   `[AC-wlan-view] undo ac protect enable`  
   ac protect enable命令用来使能全局双链路备份功能并去使能N+1备份功能。undo ac protect enable命令用来去使能全局双链路备份功能并使能N+1备份功能。缺省情况下,全局双链路备份功能未使能,N+1备份功能使能。

### 配置案例

![](assets/datacom-hcip-29/image-031-15fcf43058.png)  
已经完成各个AC和其它网络设备实现网络互通的配置。  
AC1作为AP1的主AC，AC2作为AP2的主AC，在主AC上配置主备AC信息。  
AC1的配置如下：

```
[AC1-wlan-view] ap-system-profile name ap-system1
[AC1-wlan-ap-system-prof-ap-system1] primary-access ip-address 10.23.201.1
[AC1-wlan-ap-system-prof-ap-system1] backup-access ip-address 10.23.203.1
[AC1-wlan-ap-system-prof-ap-system1] quit
[AC1-wlan-view] ap-group name ap-group1
[AC1-wlan-ap-group-ap-group1] ap-system-profile ap-system
[AC1-wlan-ap-group-ap-group1] quit
```

AC2的配置如下：

```
[AC2-wlan-view] ap-system-profile name ap-system2
[AC2-wlan-ap-system-prof-ap-system2] primary-access ip-address 10.23.202.1
[AC2-wlan-ap-system-prof-ap-system2] backup-access ip-address 10.23.203.1
[AC2-wlan-ap-system-prof-ap-system2] quit
[AC2-wlan-view] ap-group name ap-group2
[AC2-wlan-ap-group-ap-group2] ap-system-profile ap-system2
[AC2-wlan-ap-group-ap-group2] quit
```

AC3作为AP1和AP2的备AC，在备AC上配置两个AP组，保持WLAN基本业务，业务配置和主AC保持一致。  
先后在主备AC上配置N+1备份功能。配置完成后需要重启所有AP。  
AC3的配置如下

```
[AC3-wlan-view] ap-system-profile name ap-system1
[AC3-wlan-ap-system-prof-ap-system1] primary-access ip-address 10.23.201.1
[AC3-wlan-ap-system-prof-ap-system1] backup-access ip-address 10.23.203.1
[AC3-wlan-ap-system-prof-ap-system1] quit
AC3-wlan-view] ap-system-profile name ap-system2
[AC3-wlan-ap-system-prof-ap-system2] primary-access ip-address 10.23.202.1
[AC3-wlan-ap-system-prof-ap-system2] backup-access ip-address 10.23.203.1
[AC3-wlan-ap-system-prof-ap-system2] quit
[AC3-wlan-view] ap-group name ap-group1
[AC3-wlan-ap-group-ap-group1] ap-system-profile ap-system1
[AC3-wlan-ap-group-ap-group1] quit
[AC3-wlan-view] ap-group name ap-group2
[AC3-wlan-ap-group-ap-group2] ap-system-profile ap-system2
[AC3-wlan-ap-group-ap-group2] quit
```

AC的配置如下：

```
[AC1-wlan-view] undo ac protect enable
Info: Backup function has already disabled.
[AC1-wlan-view] ap-reset all
Warning: Reset AP(s), continue?[Y/N]: y
AC2-wlan-view] undo ac protect enable
Info: Backup function has already disabled.
[AC2-wlan-view] ap-reset all
Warning: Reset AP(s), continue?[Y/N]: y
[AC3-wlan-view] undo ac protect restore disable
Info: Protect restore has already enabled.
[AC3-wlan-view] undo ac protect enable
Info: Backup function has already disabled.
[AC3-wlan-view] ap-reset all
Warning: Reset AP(s), continue?[Y/N]: y
```

在主AC1上查看AC上N+1备份信息。

```
[AC1] display ac protect
------------------------------------------------------------
Protect state : disable
Protect AC IPv4 : -
Protect AC IPv6 : -
Priority : 0
Protect restore : enable
[AC1] display ap-system-profile name ap-system
---------------------------------------------------------------------------
AC priority : -
Protect AC IP address : -
Primary AC : 10.23.201.1
Backup AC : 10.23.203.1
```

在主AC2上查看AC上N+1备份信息。

```
[AC2] display ac protect
------------------------------------------------------------
Protect state : disable
Protect AC IPv4 : -
Protect AC IPv6 : -
Priority : 0
Protect restore : enable
[AC2] display ap-system-profile name ap-system
---------------------------------------------------------------------------
AC priority : -
Protect AC IP address : -
Primary AC : 10.23.202.1
Backup AC : 10.23.203.1
```

在备AC3上，查看AC上N+1备份信息。

```
[AC3] display ac protect
------------------------------------------------------------
Protect state : disable
Protect AC IPv4 : -
Protect AC IPv6 : -
Priority : 0
Protect restore : enable
[AC3-wlan-view] display ap-system-profile name ap-system1
---------------------------------------------------------------------------
AC priority : -
Protect AC IP address : -
Primary AC : 10.23.201.1
Backup AC : 10.23.203.1
...
[AC3-wlan-view] display ap-system-profile name ap-system2
---------------------------------------------------------------------------
AC priority : -
Protect AC IP address : -
Primary AC : 10.23.202.1
Backup AC : 10.23.203.1
...
...
```

### AC可靠性：小结

![](assets/datacom-hcip-29/image-032-68df0b8809.png)

# 准入控制技术

## NAC概述

NAC（Network Admission Control）称为网络接入控制，通过对接入网络的客户端和用户的认证保证网络的安全，是一种“端到端”的安全技术。  
![](assets/datacom-hcip-29/image-033-1a1e2f2d26.png)  
NAC：  
用于用户和接入设备之间的交互。  
NAC负责控制用户的接入方式（802.1X，MAC或Portal认证），接入过程中的各类参数和定时器。  
确保合法用户和接入设备建立安全稳定的连接。

## RADIUS概述

AAA可以通过多种协议来实现，在实际应用中，最常使用RADIUS协议。  
RADIUS是一种分布式的、客户端/服务器结构的信息交互协议，能保护网络不受未授权访问的干扰，常应用在既要求较高安全性、又允许远程用户访问的各种网络环境中。  
该协议定义了基于UDP（User Datagram Protocol）的RADIUS报文格式及其传输机制，并规定UDP端口1812、1813分别作为默认的认证、计费端口。  
RADIUS协议的主要特征如下：  
客户端/服务器模式  
安全的消息交互机制  
良好的扩展性  
![](assets/datacom-hcip-29/image-034-d63ec42b46.png)

## 802.1X认证

802.1X是IEEE制定的关于用户接入网络的认证标准，主要解决以太网内认证和安全方面的问题。  
802.1X认证系统为典型的Client/Server结构，包括3个实体：请求方、认证方和认证服务器。  
认证服务器通常是RADIUS服务器，用于对申请者进行认证、授权和计费。  
对于大中型企业的员工，推荐使用802.1X认证。  
![](assets/datacom-hcip-29/image-035-c4daa31fc0.png)

## MAC认证

![](assets/datacom-hcip-29/image-036-12a8620982.png)  
MAC认证是一种基于MAC地址对用户的网络访问权限进行控制的认证方法，它不需要用户安装任何客户端软件。  
接入设备在启动了MAC认证的接口上首次检测到用户的MAC地址后，即启动对该用户的认证操作。  
认证过程中，不需要用户手动输入用户名或者密码。  
MAC认证常用于哑终端（如打印机）的接入认证，或者结合认证服务器完成MAC优先的Portal认证，用户首次认证通过后，一定时间内免认证再次接入。

## Portal认证

Portal认证通常也称为Web认证，将浏览器作为认证客户端，不需要安装单独的认证客户端。  
用户上网时，必须在Portal页面进行认证，只有认证通过后才可以使用网络资源，同时服务提供商可以在Portal页面上开展业务拓展，如展示商家广告等。  
对于大中型企业的访客、商业会展和公共场所，推荐使用Portal认证。  
常用的Portal认证方式如下：  
用户名和密码方式：由前台管理员给访客申请一个临时账号，访客使用临时账号认证。  
短信认证：访客通过手机验证码方式认证。  
![](assets/datacom-hcip-29/image-037-39557581d0.png)

## MAC优先的Portal认证

![](assets/datacom-hcip-29/image-038-b741b56a46.png)  
技术背景  
用户进行Portal认证成功后，如果断开网络，重新连接时需要再次输入用户名、密码，体验差。  
MAC优先的Portal认证  
用户进行Portal认证成功后，在一定时间内断开网络重新连接，能够直接通过MAC认证接入，无需输入用户名密码重新进行Portal认证。  
该功能需要在设备配置MAC+Portal的混合认证，同时在认证服务器上开启MAC优先的Portal认证功能并配置MAC地址有效时间。

## 三种认证方式比较

NAC包括三种认证方式：802.1X认证、MAC认证和Portal认证。由于三种认证方式认证原理不同，各自适合的场景也有所差异，实际应用中，可以根据场景部署某一种合适的认证方式，也可以部署几种认证方式组成的混合认证，混合认证的组合方式以设备实际支持为准。

| 对比项 | 802.1X认证 | MAC认证 | Portal认证 |
| --- | --- | --- | --- |
| 适合场景 | 新建网络、用户集中、信息安全要求严格的场景 | 打印机、传真机等哑终端接入认证的场景 | 用户分散、用户流动性大的场景 |
| 客户端需求 | 需要 | 不需要 | 不需要 |
| 优点 | 安全性高 | 无需安装客户端 | 部署灵活 |
| 缺点 | 部署不灵活 | 需登记MAC地址，管理复杂 | 安全性不高 |

> 通过大型WLAN组网技术，用户可以更方便、更安全地接入到无线网络，并在无线网  
> 络覆盖区域内自由移动，彻底摆脱有线网络的束缚。  
> 本文主要介绍了企业大型WLAN组网技术，包括：WLAN大型组网架构、WLAN大型  
> 组网关键技术、漫游技术、高可靠性技术以及准入控制技术等。
