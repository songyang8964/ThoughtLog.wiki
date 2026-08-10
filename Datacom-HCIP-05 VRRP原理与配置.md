# Datacom-HCIP-05 VRRP原理与配置

目录

- [VRRP技术概述](#vrrp技术概述)
  - [单网关面临的问题](#单网关面临的问题)
  - [VRRP概述](#vrrp概述)
  - [VRRP的基本概念](#vrrp的基本概念)
  - [VRRP报文格式](#vrrp报文格式)
  - [VRRP定时器](#vrrp定时器)
- [VRRP技术原理](#vrrp技术原理)
  - [VRRP状态机](#vrrp状态机)
  - [VRRP协议状态](#vrrp协议状态)
  - [VRRP主备选举](#vrrp主备选举)
  - [VRRP主备切换](#vrrp主备切换)
  - [VRRP主备回切](#vrrp主备回切)
- [VRRP典型应用](#vrrp典型应用)
  - [VRRP负载分担](#vrrp负载分担)
  - [VRRP监视上行端口](#vrrp监视上行端口)
  - [VRRP与BFD联动](#vrrp与bfd联动)
  - [VRRP与MSTP结合应用](#vrrp与mstp结合应用)
- [VRRP基本配置](#vrrp基本配置)
  - [VRRP常用配置命令](#vrrp常用配置命令)
  - [VRRP基础配置实例](#vrrp基础配置实例)

局域网中的用户终端通常采用配置一个默认网关的形式访问外部网络，如果默认网关设备发生故障，那么所有用户终端访问外部网络的流量将会中断。可以通过部署多个网关的方式来解决单点故障，但是需要解决多个网关之间的冲突问题。  
VRRP（Virtual Router Redundancy Protocol，虚拟路由器冗余协议）既能够实现网关的备份，又能解决多个网关之间互相冲突的问题，从而提高网络可靠性。  
本课程主要介绍VRRP的工作原理与基本配置，以及在网络中的典型应用。

# VRRP技术概述

## 单网关面临的问题

当网关Router出现故障时，本网段内以该设备为网关的主机都不能与Internet进行通信。

![](assets/datacom-hcip-05/image-001-702c53c1b3.png)

## VRRP概述

通过把几台路由设备联合组成一台虚拟的“路由设备”，使用一定的机制保证当主机的下一跳路由设备出现故障时，及时将业务切换到备份路由设备，从而保持通讯的连续性和可靠性。

![](assets/datacom-hcip-05/image-002-998aa56a6e.png)

## VRRP的基本概念

VRRP路由器：运行VRRP协议的路由器，如R1和R2。VRRP是配置在路由器的接口上的，而且也是基于接口来工作的。  
VRID：一个VRRP组（VRRP Group）由多台协同工作的路由器（的接口）组成，使用相同的VRID（Virtual RouterIdentifier，虚拟路由器标识符）进行标识。属于同一个VRRP组的路由器之间交互VRRP协议报文并产生一台虚拟“路由器”。一个VRRP组中只能出现一台Master路由器。

![](assets/datacom-hcip-05/image-003-b1a0d60d61.png)

虚拟路由器：VRRP为每一个组抽象出一台虚拟“路由器”（Virtual Router），该路由器并非真实存在的物理设备，而是由VRRP虚拟出来的逻辑设备。一个VRRP组只会产生一台虚拟路由器。  
虚拟IP地址及虚拟MAC地址：虚拟路由器拥有自己的IP地址以及MAC地址，其中IP地址由网络管理员在配置VRRP时指定，一台虚拟路由器可以有一个或多个IP地址，通常情况下用户使用该地址作为网关地址。而虚拟MAC地址的格式是“0000-5e00-01xx”，其中xx为VRID。

![](assets/datacom-hcip-05/image-004-74ab925a42.png)

Master路由器：“Master路由器”在一个VRRP组中承担报文转发任务。在每一个VRRP组中，只有Master路由器才会响应针对虚拟IP地址的ARP Request。Master路由器会以一定的时间间隔周期性地发送VRRP报文，以便通知同一个VRRP组中的Backup路由器关于自己的存活情况。  
Backup路由器：也被称为备份路由器。Backup路由器将会实时侦听Master路由器发送出来的VRRP报文，它随时准备接替Master路由器的工作。  
Priority：优先级值是选举Master路由器和Backup路由器的依据，优先级取值范围0-255，值越大越优先，值相等则比较接口IP地址大小，大者优先。

![](assets/datacom-hcip-05/image-005-0b11d32fe6.png)

## VRRP报文格式

VRRP只有一种报文，即Advertisement报文，基于组播方式发送，因此只能在同一个广播域传递。Advertisement报文的目的组播地址为224.0.0.18。

![](assets/datacom-hcip-05/image-006-8cf6587376.png)

## VRRP定时器

在VRRP协议工作过程中，VRRP定义了两个定时器：  
ADVER_INTERVAL定时器：Master发送VRRP通告报文时间周期，缺省值为1秒。  
MASTER_DOWN定时器：Backup设备监听该定时器超时后，会变为Master状态。  
MASTER_DOWN定时器计算公式如下：  
MASTER_DOWN =（3* ADVER_INTERVAL）+ Skew_time（偏移时间）  
其中，Skew_Time=（256–Priority）/256

# VRRP技术原理

## VRRP状态机

VRRP协议状态机有三种状态：Initialize（初始状态）、Master（活动状态）、Backup（备份状态）。

![](assets/datacom-hcip-05/image-007-ae5dfdd1f6.png)

## VRRP协议状态

Master状态

1. 定期（ADVER_INTERVAL）发送VRRP报文。
2. 以虚拟MAC地址响应对虚拟IP地址的ARP请求。
3. 转发目的MAC地址为虚拟MAC地址的IP报文。
4. 默认允许ping通虚拟IP地址。
5. 当多台设备同时为Master时，若设备收到与自己优先级相同的报文时，会进一步比较IP地址的大小。如果收到报文的源IP地址比自己大，则切换到Backup状态，否则保持Master状态。

Backup状态

1. 接收Master设备发送的VRRP报文，判断Master设备的状态是否正常。
2. 对虚拟IP地址的ARP请求，不做响应。
3. 丢弃目的MAC地址为虚拟MAC地址的IP报文。
4. 丢弃目的IP地址为虚拟IP地址的IP报文。
5. 如果收到优先级和自己相同或者比自己优先级大的报文时，重置MASTER_DOWN定时器，不进一步比较IP地址的大小。

## VRRP主备选举

VRRP优先级不相等时主备选举过程

1. R1的接口VRRP优先级为200，R2的接口VRRP优先级为100，两台设备完成初始化后首先切换至Backup状态。
2. R1与R2根据各自MASTER_DOWN定时器超时时间由Backup切换到Master状态，所以R1比R2更快切换至Master状态。
3. R1和R2通过相互发送VRRP报文进行Master选举，优先级高的被选举为Master设备，因此R1被选为Master路由器 。
4. R1被选举为Master路由器后，立即发送免费ARP报文将虚拟MAC地址通告给与它连接的设备和主机。

![](assets/datacom-hcip-05/image-008-5d875d371d.png)

VRRP优先级相等时主备选举过程

1. R1与R2的GE0/0/0接口VRRP优先级都是200，两台设备完成初始化后首先切换至Backup状态。
2. 由于优先级相同，R1与R2的MASTER_DOWN定时器超时后，同时由Backup状态切换至Master状态。
3. R1与R2交换VRRP报文，优先级一样，通过比较接口IP地址选举Master路由器，由于R2的接口IP地址大于R1的接口IP地址，因此R2被选举为Master路由器。
4. R2被选举为Master路由器后，立即发送免费ARP报文将虚拟MAC地址通告给与它连接的设备和主机。

![](assets/datacom-hcip-05/image-009-24bab37374.png)

当路由器接口被配置为VRRP的IP地址拥有者时（接口IP地址与Virtual IP相同），路由器无需等待任何定时器超时，可以直接切换至Master状态。  
配置为IP地址拥有者时主备选举过程

1. R1与R2的GE0/0/0接口VRRP优先级都采用默认配置（默认为100），但是R1的GE0/0/0接口IP地址与Virtual IP地址相同。
2. R1的GE0/0/0接口直接切换至Master状态，R1成为Master路由器。

![](assets/datacom-hcip-05/image-010-5be3a17e53.png)

## VRRP主备切换

![](assets/datacom-hcip-05/image-011-7621dea070.png)

## VRRP主备回切

1. 正常情况下，由Master设备负责转发用户报文，如图所示，所有用户流量通过R1到达Internet。

![](assets/datacom-hcip-05/image-012-791453e7c3.png)

2. 当R1出现故障时，网络会重新进行VRRP主备选举，如图所示，此时R2会成为新的Master设备负责转发用户报文。

![](assets/datacom-hcip-05/image-013-47cb377a5f.png)

3. 当R1从故障恢复后，网络将重新进行VRRP主备选举，由于R1的优先级大于R2，所以R1又重新成为新的Master设备负责转发用户报文。

VRRP抢占模式（Preempt Mode） ：  
抢占模式（默认激活）：如果Backup路由器激活了抢占功能，那么当它发现Master路由器的优先级比自己更低时，它将立即切换至Master状态，成为新的Master路由器  
非抢占模式：如果Backup路由器没有激活抢占功能，那么即使它发现Master路由器的优先级比自己更低，也只能依然保持Backup状态，直到Master路由器失效。

![](assets/datacom-hcip-05/image-014-56e51982fe.png)

# VRRP典型应用

## VRRP负载分担

通过创建多个虚拟路由器，每个物理路由器在不同的VRRP组中扮演不同的角色，不同虚拟路由器的Virtual IP作为不同的内网网关地址可以实现流量转发负载分担。

![](assets/datacom-hcip-05/image-015-92bd32ea2f.png)

## VRRP监视上行端口

![](assets/datacom-hcip-05/image-016-38ec43334c.png)

## VRRP与BFD联动

![](assets/datacom-hcip-05/image-017-045b02efec.png)

## VRRP与MSTP结合应用

![](assets/datacom-hcip-05/image-018-9b6ea36e40.png)

# VRRP基本配置

## VRRP常用配置命令

1.创建VRRP备份组并给备份组配置虚拟IP地址  
`[interface-GigabitEthernet0/0/0] vrrp vrid virtual-router-id virtual-ip virtual-address`  
注意:各备份组之间的虚拟IP地址不能重复;同属一个备份组的设备接口需使用相同的VRID。  
2. 配置路由器在备份组中的优先级  
`[interface-GigabitEthernet0/0/0] vrrp vrid virtual-router-id priority priority-value`  
注意:通常情况下,Master设备的优先级应高于Backup设备。  
3. 配置备份组中设备的抢占延迟时间  
`[interface-GigabitEthernet0/0/0] vrrp vrid virtual-router-id preempt-mode timer delay delay-value`  
4. 配置VRRP备份组中设备采用非抢占模式  
`[interface-GigabitEthernet0/0/0] vrrp vrid virtual-router-id preempt-mode disable`  
缺省情况下,抢占模式已被激活。  
5. 配置VRRP备份组监视接口  
`[interface-GigabitEthernet0/0/0] vrrp vrid virtual-router-id track interface interface-type interface-number [increased value-increased | reduced value-decreased ]`  
可配置设备当检测到上行接口或链路出现故障时,增加或者减少自身优先级,IP地址拥有者和Eth-trunk成员口不允许配置VRRP监视功能。  
6. 配置VRRP备份组联动普通BFD会话  
`[interface-GigabitEthernet0/0/0] vrrp vrid virtual-router-id track bfd-session { bfd-session-id | session-name bfd-configure-name } [ increased value-increased | reduced value-reduced ]`  
如果选择参数session-name bfd-configure-name,可以绑定静态BFD会话或者标识符自协商的静态BFD会话。  
如果选择参数bfd-session-id,只能绑定静态BFD会话。

## VRRP基础配置实例

配置要求：  
R1与R2组成一个VRRP备份组，其中R1为Master，R2为Backup；  
Master设备故障恢复时采用抢占模式，抢占延时10秒；  
Master设备监视上行接口状态实现VRRP主备自动切换。

![](assets/datacom-hcip-05/image-019-da18ed4faa.png)

R1配置如下:

```
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] ip address 192.168.1.253 24
[R1-GigabitEthernet0/0/0] vrrp vrid 1 virtual-ip 192.168.1.254
[R1-GigabitEthernet0/0/0] vrrp vrid 1 priority 120
[R1-GigabitEthernet0/0/0] vrrp vrid 1 preempt-mode timer delay 10
[R1-GigabitEthernet0/0/0] vrrp vrid 1 track interface GigabitEthernet0/0/1 reduced 30
```

R2配置如下:

```
[R2] interface GigabitEthernet0/0/0
[R2-GigabitEthernet0/0/0] ip address 192.168.1.252 24
[R2-GigabitEthernet0/0/0] vrrp vrid 1 virtual-ip 192.168.1.254
[R2-GigabitEthernet0/0/0] vrrp vrid 1 priority 110
```

VRRP基础配置验证

```
[R1]display vrrp
 GigabitEthernet0/0/0 | Virtual Router 1 #VRRP组ID为 1
 State : Master #本设备在组中状态为Master
 Virtual IP : 192.168.1.254
 Master IP : 192.168.1.253
 PriorityRun : 120 #接口在本VRRP组中优先级为120
 PriorityConfig : 120
 MasterPriority : 120
 Preempt : YES Delay Time : 10 s #开启抢占模式，且延迟时间为10秒
 TimerRun : 1 s
 TimerConfig : 1 s
 Auth type : NONE
 Virtual MAC : 0000-5e00-0101
 Check TTL : YES
 Config type : normal-vrrp
 Track IF : GigabitEthernet0/0/1 Priority reduced : 30
 IF state : UP
```

```
[R2]display vrrp
 GigabitEthernet0/0/0 | Virtual Router 1
 State : Backup #本设备在组中状态为Backup
 Virtual IP : 192.168.1.254
 Master IP : 192.168.1.253
 PriorityRun : 110 #接口在本VRRP组中优先级为110
 PriorityConfig : 110
 MasterPriority : 120
 Preempt : YES Delay Time : 0 s #开启抢占模式，延迟时间为0秒
 TimerRun : 1 s
 TimerConfig : 1 s
 Auth type : NONE
 Virtual MAC : 0000-5e00-0101
 Check TTL : YES
 Config type : normal-vrrp
```
