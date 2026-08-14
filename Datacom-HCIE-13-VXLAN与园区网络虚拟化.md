# Datacom-HCIE-13 VXLAN与园区网络虚拟化

目录

- [VXLAN及园区网络虚拟化技术背景](#vxlan及园区网络虚拟化技术背景)
  - [技术背景：虚拟化被企业广泛部署](#技术背景虚拟化被企业广泛部署)
  - [网络的新需求：二层扩展](#网络的新需求二层扩展)
  - [网络的新需求：多租户隔离](#网络的新需求多租户隔离)
  - [传统网络面临的问题](#传统网络面临的问题)
- [VXLAN的基本概念](#vxlan的基本概念)
  - [VXLAN简介](#vxlan简介)
  - [VXLAN在数据中心的应用](#vxlan在数据中心的应用)
  - [在园区网络中使用VXLAN实现“一网多用”](#在园区网络中使用vxlan实现一网多用)
  - [为什么选择VXLAN实现园区网络虚拟化](#为什么选择vxlan实现园区网络虚拟化)
  - [VXLAN的报文格式](#vxlan的报文格式)
  - [NVE](#nve)
  - [VTEP](#vtep)
  - [VNI与BD](#vni与bd)
  - [VAP](#vap)
  - [Border与Edge 网关](#border与edge-网关)
    - [VXLAN基本概念：VBDIF](#vxlan基本概念vbdif)
    - [VXLAN基本概念：分布式与集中式网关](#vxlan基本概念分布式与集中式网关)
- [工作原理](#工作原理)
  - [隧道建立](#隧道建立)
    - [VXLAN隧道的建立方式](#vxlan隧道的建立方式)
    - [静态VXLAN隧道](#静态vxlan隧道)
  - [MAC地址学习](#mac地址学习)
    - [VXLAN MAC地址表项](#vxlan-mac地址表项)
    - [MAC地址动态学习](#mac地址动态学习)
  - [数据帧转发](#数据帧转发)
    - [同子网已知目的地址单播报文转发](#同子网已知目的地址单播报文转发)
    - [BUM流量转发](#bum流量转发)
    - [跨子网转发](#跨子网转发)
- [基本配置](#基本配置)
  - [VXLAN配置介绍](#vxlan配置介绍)
  - [配置案例：同子网互访](#配置案例同子网互访)
  - [配置案例：不同子网互访 (集中式网关)](#配置案例不同子网互访-集中式网关)
- [BGP EVPN](#bgp-evpn)
  - [基本概念](#基本概念)
    - [使用BGP EVPN作为控制面协议](#使用bgp-evpn作为控制面协议)
    - [BGP EVPN概述](#bgp-evpn概述)
    - [EVPN NLRI](#evpn-nlri)
    - [Extended Community](#extended-community)
    - [EVPN VPN-Instance](#evpn-vpn-instance)
  - [BGP EVPN路由](#bgp-evpn路由)
    - [Type 2路由](#type-2路由)
      - [Type 2类路由描述](#type-2类路由描述)
      - [主机MAC地址通告](#主机mac地址通告)
      - [主机ARP通告](#主机arp通告)
      - [分布式网关下的跨子网通信](#分布式网关下的跨子网通信)
      - [非对称IRB转发](#非对称irb转发)
      - [对称IRB转发](#对称irb转发)
      - [EVPN RT、IP VPN RT](#evpn-rtip-vpn-rt)
      - [对称IRB转发：主机IP路由通告 (IRB路由)](#对称irb转发主机ip路由通告-irb路由)
      - [对称IRB转发：通信过程](#对称irb转发通信过程)
    - [Type 3路由](#type-3路由)
      - [Type 3类路由描述](#type-3类路由描述)
      - [建立VXLAN隧道](#建立vxlan隧道)
    - [Type 5路由](#type-5路由)
      - [Type 5类路由描述](#type-5类路由描述)
      - [通告IP前缀路由的应用场景](#通告ip前缀路由的应用场景)
  - [BGP EVPN特性](#bgp-evpn特性)
    - [ARP广播抑制](#arp广播抑制)
    - [主机信息收集](#主机信息收集)
    - [本地ARP代理](#本地arp代理)
    - [分布式网关](#分布式网关)
    - [MAC Mobility](#mac-mobility)
- [园区网络虚拟化](#园区网络虚拟化)
  - [架构概述：网络节点](#架构概述网络节点)
  - [Underlay和Fabric](#underlay和fabric)
  - [Overlay](#overlay)
  - [什么是VN](#什么是vn)
    - [创建VN](#创建vn)
  - [典型案例分析：需求](#典型案例分析需求)
  - [典型案例分析：Fabric管理](#典型案例分析fabric管理)
  - [典型案例分析：VN管理](#典型案例分析vn管理)
  - [典型案例分析：隧道建立](#典型案例分析隧道建立)
  - [典型案例分析：地址获取](#典型案例分析地址获取)
  - [典型案例分析：同子网互访](#典型案例分析同子网互访)
  - [典型案例分析：跨子网互访](#典型案例分析跨子网互访)
  - [典型案例分析：访问外部网络](#典型案例分析访问外部网络)

  
RFC定义了VLAN扩展方案VXLAN（Virtual eXtensible Local Area Network，虚拟扩展局域网）。VXLAN采用MAC in UDP封装方式，是NVO3（Network Virtualization over Layer 3）中的一种网络虚拟化技术。  
VXLAN早已被广泛应用于数据中心网络。随着园区网络的业务需求越来越灵活、园区网络虚拟化的需求及网络自动化的需求越来越强烈，VXLAN开始进入园区网络，搭配园区SDN控制器实现更多用户价值。  
本文将介绍VXLAN的基本概念、基本工作原理，以及在园区网络中实现“一网多用”的典型应用场景。

# VXLAN及园区网络虚拟化技术背景

## 技术背景：虚拟化被企业广泛部署

虚拟化技术具有降低IT成本、提高业务部署灵活性和降低运维成本等优势。越来越多的企业选择在数据中心或园区IT设施使用云计算或虚拟化技术。  
在企业选择虚拟化架构后，业务将以虚拟机方式部署于服务器集群中。  
![](assets/datacom-hcie-13/image-001-a4831277a4.png)

## 网络的新需求：二层扩展

虚拟化/云计算集群内允许虚拟机任意迁移，导致相同业务（相同网段）虚拟机可能运行在不同的服务器，或同一个虚拟机（一个IP）先后运行在不同的服务器（物理位置）。  
物理服务器可能分布在地理位置跨度非常大的机房，因此需要使用三层进行互联。  

### 相同业务有二层互通需求
左边服务器上有一台虚拟机叫Web1,右边服务器上有一台虚拟机叫Web2。它们都是Web业务,属于同一个角色组。

在云平台做资源调度的时候,同一个业务的虚拟机不会全部放在一台物理机上,原因很简单:如果那台物理机宕机,整个业务就全挂了。所以云平台会把Web1分配到左边这台服务器,Web2分配到右边那台服务器,做分散部署。

Web1和Web2既然是同一个业务,网络管理员在规划的时候会把它们放进同一个子网,比如都是10.0.1.0/24。这意味着Web1的操作系统在和Web2通信时,会判断"目的IP和我同网段",然后直接发ARP广播去问Web2的MAC地址,走二层直接通信,不经过网关路由。

但现在的物理现实是:Web1跑在左边的服务器上,Web2跑在右边的服务器上,两台服务器之间连的是三层网络。三层网络的一个基本特性是不转发广播帧,所以Web1发出的ARP广播根本到不了Web2。

Web1认为Web2就在自己旁边(因为同网段),但物理上Web2隔着一个三层网络,广播过不去,通信建立不起来
![](assets/datacom-hcie-13/image-002-a174ddfc37.png)

## 网络的新需求：多租户隔离

云化场景一般支持多租户，即不同用户共享物理资源。这对网络提出两个需求：**租户间隔离**和**租户内互访**。


### 一、租户间隔离

租户可能配置相同的MAC和IP地址，需要考虑物理网络承载隔离的问题，并且存在海量的用户需要进行隔离。

不同租户是各自独立规划网络的，他们完全可能用了一模一样的IP地址和MAC地址。比如租户1给自己的虚拟机配了10.0.1.10，租户2也给自己的虚拟机配了10.0.1.10，这在公有云里非常正常，因为租户之间互相不知道对方的存在。如果没有隔离机制，这两个10.0.1.10的ARP广播会互相干扰，流量会串，整个网络就乱了。

### 二、租户内互访

租户内相同网段能够直接进行二层通信，即便处于不同物理位置的机房中。

租户内互访就是一个租户自己的虚拟机之间互相通信。举个具体例子：

你是租户1，你在华为云上买了两台虚拟机，自己给它们配了IP：

- 虚拟机A：10.0.1.10
- 虚拟机B：10.0.1.11

你把它们放在同一个子网10.0.1.0/24里，你的业务需要A和B之间互相通信，比如A是Web服务器要去访问B这个数据库。这就是"租户内互访"——你作为一个租户，你自己的虚拟机之间的通信。

问题在于，虽然你把A和B配在了同一个子网里，但华为云底层可能把虚拟机A调度到了Dublin机房的物理机上，虚拟机B调度到了Amsterdam机房的物理机上。这两台物理机之间隔着三层路由网络。

但你作为租户不管这些，你只知道"我的两台机器都是10.0.1.x，它们应该能直接通"，你甚至不知道它们跑在哪台物理机上。云平台有责任让你的这两台虚拟机之间的二层通信正常工作，不管底层物理上它们被调度到了哪里。
![](assets/datacom-hcie-13/image-003-ab850a9bb4.png)

## 传统网络面临的问题

![](assets/datacom-hcie-13/image-004-61225ed815.png)

### 虚拟机规模受设备表项规格限制

传统二层网络里，交换机需要维护一张MAC地址表，记录"哪个MAC地址在哪个端口后面"。没有虚拟化之前，一台物理服务器只有一个MAC地址（或者几个，对应几个物理网卡），交换机的MAC表压力不大。

虚拟化之后，一台物理服务器上可能跑几十台甚至上百台虚拟机，每台虚拟机都有自己独立的MAC地址，全部从同一个物理端口接入交换机。交换机要学习和记录的MAC条目数量暴增几十倍。但交换机的MAC表是硬件资源，容量是固定的（比如几万条、十几万条），芯片规格决定了上限。

### 网络隔离能力限制

在没有虚拟化的传统网络里，4094个VLAN绰绰有余，一个企业的部门、业务分区根本用不完。但在大型公有云场景下，每个租户至少需要一个独立的隔离域，很多租户还需要多个子网各自隔离。租户数量可能是几万、几十万级别，4094个VLAN ID根本不够分。

而且VLAN是静态配置的，需要在每台交换机上手动或批量下发VLAN配置，虚拟机迁移到新的物理机时，沿路所有交换机都要提前配好对应的VLAN，否则流量会被丢弃。这在大规模动态调度的云环境里运维成本极高，"无法满足网络动态调整的需求"说的就是这个意思。

### 虚拟机迁移范围受限：为什么需要迁移、为什么必须在同一个二层网络中

**为什么有虚拟机迁移的需求**

虚拟机把物理服务器抽象成了可以任意搬动的软件实体，这带来几类典型的迁移场景：

- **负载均衡**：某台物理机资源（CPU/内存）压力过高，把上面的虚拟机迁移到负载较轻的物理机上，做资源再平衡
- **硬件维护**：物理机需要下电检修、升级，先把上面运行的虚拟机迁移走，业务不中断，维护完再迁回来或留在新机器上
- **故障规避**：物理机出现硬件亚健康迹象（如内存报错增多），提前把虚拟机迁走，避免真正宕机造成业务中断

这些场景的共同要求是：迁移过程中业务不能中断，即热迁移（Live Migration）。

**为什么迁移必须发生在同一个二层网络中**

约束的根源在于：热迁移本质上是把虚拟机的内存状态、CPU状态原样搬到新的物理机上继续运行，不会触碰虚拟机操作系统内部的任何网络配置。也就是说，迁移前后虚拟机的IP、网关、路由表全部原封不动。

配置不变，导致虚拟机的行为逻辑也不变：虚拟机操作系统不知道自己被迁移了，迁移后依然靠ARP广播去找网关、找同网段邻居的MAC地址。而ARP广播的传播范围被物理二层广播域的边界严格限定，三层设备默认不转发广播帧。

如果迁移到了另一个二层网络，新物理机所在的二层域里很可能根本不存在虚拟机原来配置的那个网关地址，ARP广播找不到任何应答，跨网段流量发不出去，同网段通信也中断。虚拟机本身没有宕机，但网络完全不通，效果上和宕机没有区别。

只有迁移后的物理机仍处于虚拟机原来所在的那个二层广播域中，ARP广播才能被正确应答，通信才能无缝延续。这正是传统网络架构下虚拟机迁移范围被限制在一个VLAN覆盖范围内的根本原因。


# VXLAN的基本概念

## VXLAN简介

VXLAN在本质上是一种VPN技术，和GRE类似，能够在任意路由可达的物理网络（Underlay网络）上叠加二层虚拟网络（Overlay网络），通过VXLAN网关之间的VXLAN隧道实现VXLAN网络内部的互通，同时，也可以实现与传统的非VXLAN网络的互通。  
VXLAN通过采用MAC in UDP封装来延伸二层网络，将以太报文封装在IP报文之上，通过路由在网络中传输，无需关注虚拟机的MAC地址。且三层网络无网络结构限制，具备大规模扩展能力。通过路由网络，虚拟机迁移不受网络架构限制。  
![](assets/datacom-hcie-13/image-005-38a6284f5c.png)

## VXLAN在数据中心的应用

在数据中心中采用Spine-Leaf两层物理架构，结合VXLAN应用。  
Spine节点执行路由转发，转发时不感知VXLAN。Leaf节点负责资源接入，完成VXLAN封装及解封装。  
数据中心的业务均由VXLAN承载。  
![](assets/datacom-hcie-13/image-006-11c0a4e7d4.png)

## 在园区网络中使用VXLAN实现“一网多用”

![](assets/datacom-hcie-13/image-007-42ee6a4d49.png)

## 为什么选择VXLAN实现园区网络虚拟化

![](assets/datacom-hcie-13/image-008-115dbc2025.png)

## VXLAN的报文格式

![](assets/datacom-hcie-13/image-009-fbe7748097.png)
### 封装的本质：在前面加字节

一个网络包在线路上就是一串bit，从头发到尾。接收方从头开始读，先读到什么就当作什么头部。

虚拟机发出的原始以太网帧本来是这样一串：

```
[以太网头][IP头][数据]
```

VXLAN封装做的事，就是在这串东西前面再摞上几段新的头：

```
[Outer Ethernet][Outer IP][Outer UDP][VXLAN header][Inner Ethernet][Inner IP][Payload]
                                                    └────────── 原始帧，一字节未动 ─────────┘
```

封装不是把原来的东西塞进容器里变形，就是单纯在它前面加字节。

### "MAC in UDP"和"以太网帧封装在IP报文里"是同一件事

两句话说的是同一串bit，区别只在于从哪一格开始往后数。

**从 Outer IP header 开始数** —— 后面所有内容凑在一起正好是一个标准IP报文，其数据部分是"Outer UDP + VXLAN header + 原始帧"。所以说：以太网帧封装在IP报文里。

**从 Outer UDP header 开始数** —— 后面的数据部分是"VXLAN header + 原始帧"，核心就是一个完整的MAC帧。所以说：MAC in UDP。

不是两种封装方式，是同一个结构的两个描述起点。


### L2 over L3

- **L2** 指里面那段 `Inner Ethernet + Inner IP + Payload`。这是虚拟机发出的原始二层帧，ARP、MAC寻址等二层语义完整保留，虚拟机以为自己就在一个普通二层网络里。
- **L3** 指外面那段，从 `Outer IP header` 起，是一个标准IP报文，能在任何三层路由网络里转发。
- **over** 就是"被背着走"——L2那段东西，被L3那段东西背着走。

完整的原始二层帧被当作数据整体塞进外层IP包。对端VTEP解封装时原样取出，交给目的虚拟机的还是它本该收到的那个完整帧。在物理网络里传输时，交换机路由器只看外层IP头做转发决策——查路由表、走ECMP、处理TTL，和转发普通IP包没有区别，完全不知道里面装的是什么。

**内层是二层帧，底层承载它的是纯三层IP转发，这就是L2 over L3**


### 字段解释

| 层次 | 关键内容 |
|------|---------|
| Outer Ethernet header | 下一跳MAC，每经一跳被替换 |
| Outer IP header | 源IP = 本端VTEP，目的IP = 对端VTEP |
| Outer UDP header | 目的端口固定4789；源端口由内层五元组hash生成，供underlay做ECMP |
| VXLAN header | 8字节 = Flags(8bit，固定00001000) + Reserved(24bit) + **VNI(24bit)** + Reserved(8bit) |
| Inner Ethernet / IP / Payload | 原始二层帧，原封不动 |

## NVE

NVE（Network Virtualization Edge，网络虚拟边缘）：  
是实现网络虚拟化功能的网络实体，可以是硬件交换机也可以是软件交换机。  
NVE在三层网络上构建二层虚拟网络，是运行VXLAN的设备。图中SW1和SW2都是NVE。  
![](assets/datacom-hcie-13/image-010-67fba8ac50.png)

## VTEP

VTEP（VXLAN Tunnel Endpoints，VXLAN隧道端点）：  
VTEP是VXLAN隧道端点，位于NVE中，用于VXLAN报文的封装和解封装。  
VXLAN报文（其外层IP头部）中源IP地址为源端VTEP的IP地址，目的IP地址为目的端VTEP的IP地址。  
![](assets/datacom-hcie-13/image-011-43965c5ec6.png)

## VNI与BD

VXLAN基本概念：VNI与BD  
VNI（VXLAN Network Identifier，VXLAN网络标识）：  
类似VLAN ID，用于区分VXLAN段。不同VXLAN段的虚拟机不能直接二层相互通信。  
一个租户可以有一个或多个VNI，VNI长度为24 bit，支持多达16 M的租户。  
BD（Bridge Domain，桥域）：  
类似传统网络中采用VLAN划分广播域，在VXLAN网络中一个BD就标识一个大二层广播域。  
VNI以1:1方式映射到广播域BD，同一个BD内的终端可以进行二层互通。  
![](assets/datacom-hcie-13/image-012-4bcca52954.png)

## VAP
 
VAP（Virtual Access Point，虚拟接入点）：  
### VAP要解决什么问题
实现VXLAN的业务接入。  
VAP有两种配置方式，二层子接口方式或者VLAN绑定方式：  
二层子接口方式接入，例如在SW1创建二层子接口关联BD 10，则这个子接口下的特定流量会被注入到BD 10。  
VLAN绑定方式接入，例如在SW2配置VLAN 10与广播域BD 10关联，则所有VLAN10的流量会被注入到BD 10。  
![](assets/datacom-hcie-13/image-013-ce8b11c415.png)
### VAP的两种配置方式

VAP有两种实现手段，判断流量归属的依据不同：

#### 二层子接口方式

创建一个二层子接口（如`G0/0/1.1`），直接把这个子接口绑定到某个BD。设备靠"流量从哪个接口进来"判断归属，不局限于VLAN Tag本身，可以配置更精细的匹配条件（特定VLAN、VLAN范围、不带Tag的流量等），适合需要精细化控制入方向流量的场景。

#### VLAN绑定方式

直接把某个VLAN ID（如VLAN 10）与BD关联。设备靠"帧上打的VLAN Tag"判断归属：凡是打了这个VLAN标签的流量，不管从哪个物理口进来，统统被归入对应的BD。这是最直接、最常见的方式，本质上就是"VLAN到VNI的映射"落到具体配置上的体现。

#### 案例（SW1/SW2互通）

PC1（192.168.1.1/24）接SW1，SW1用**子接口方式**：`G0/0/1.1`绑定BD 10。
PC2（192.168.1.2/24）接SW2，SW2用**VLAN绑定方式**：VLAN 10关联BD 10。

两种方式虽然判断依据不同，但最终效果一致：PC1的流量经SW1封装进BD 10对应的VNI，通过VXLAN隧道送到SW2；SW2解封装后按BD 10找到对应的VLAN 10，打上标签转发给PC2。对PC1、PC2而言，两者感知不到中间的差异，只是在同一个192.168.1.0/24网段里正常二层互通。

## Border与Edge 网关

![](assets/datacom-hcie-13/image-014-e99785c3f0.png)  

Edge和Border描述的是流量进出VXLAN网络的功能角色，和Leaf/Spine（物理拓扑位置）是不同维度的分类。
Edge连终端，是流量的入口；Border连外部网络，是流量的出口。VXLAN内部流量（虚拟机之间）只走Edge，不经过Border；只要跨越VXLAN网络边界，就必须经过Border。

### Edge：对内入口

VXLAN网络最外圈的接入设备，PC、服务器接在它上面。传统的、未封装的以太网流量要进VXLAN网络，必须先经过Edge做VXLAN封装。

Edge本质上就是VTEP，只是从"拓扑角色"角度换了个名字。

### Border：对外出口

VXLAN网络和外部网络（互联网、总部网络）之间的关口，处理两个方向：外部流量进入VXLAN、VXLAN内部流量访问外部。连接的对象通常是路由器、防火墙这类具备三层转发能力的设备 
![](assets/datacom-hcie-13/image-015-e2e4f27190.png)

## VXLAN基本概念：VBDIF

![](assets/datacom-hcie-13/image-016-0da0e88543.png)  
类似于传统网络中采用VLANIF实现不同广播域互通，在VXLAN中引入了VBDIF的概念。  
VBDIF接口在VXLAN三层网关上配置，是基于BD创建的三层逻辑接口。  
通过VBDIF接口可实现不同网段的用户通过VXLAN网络通信，及VXLAN网络和非VXLAN网络间的通信，也可实现二层网络接入三层网络。

## VXLAN基本概念：分布式与集中式网关

![](assets/datacom-hcie-13/image-017-b74257548c.png)

# 工作原理

## 隧道建立

### VXLAN隧道的建立方式

VXLAN隧道由一对VTEP确定，报文在VTEP设备进行封装之后在VXLAN隧道中依靠路由进行传输。只要VXLAN隧道的两端VTEP是三层路由可达的，VXLAN隧道就可以建立成功。  
根据VXLAN隧道的创建方式将VXLAN隧道分为以下两种：  
静态隧道：通过用户手工配置本端和远端的VNI、VTEP IP地址和头端复制列表（head-end peerlist）来完成。  
动态隧道：通过BGP EVPN（Ethernet VPN，以太网虚拟私有网络）方式动态建立VXLAN隧道。在VTEP之间建立BGP EVPN对等体，然后对等体之间利用BGP EVPN路由来互相传递VNI和VTEP IP地址信息，从而实现动态地建立VXLAN隧道。

### 静态VXLAN隧道

静态VXLAN隧道没有控制平面，只是数据传输时的隧道封装，类似于GRE VPN。  
头端复制列表中的地址，即进行隧道封装传输时可封装的隧道目的地址。  
![](assets/datacom-hcie-13/image-018-65de721081.png)

## MAC地址学习

### VXLAN MAC地址表项

VXLAN实现的是在Overlay网络中进行二层转发，转发单播数据帧依赖的依旧是MAC地址表项。  
VTEP接收到BD内来自本地的数据帧，将数据帧的源MAC地址添加到该BD的MAC地址表中，出接口为收到数据帧的接口。  
该表项用于指导发往本VTEP下连接终端的数据帧的转发。  
![](assets/datacom-hcie-13/image-019-93f0014086.png)

### MAC地址动态学习

转发属于远端VTEP下所连接设备的数据帧，需要先学习到远端设备的MAC地址。  
该过程与传统MAC地址表形成过程类似，依赖于主机之间的报文交互，一般通过ARP报文交互形成MAC地址表项。  
![](assets/datacom-hcie-13/image-020-e968c88727.png)  
![](assets/datacom-hcie-13/image-021-0626af6a83.png)

## 数据帧转发

### 同子网已知目的地址单播报文转发

![](assets/datacom-hcie-13/image-022-f5ca293fc5.png)

### BUM流量转发

传输BUM（Broadcast、Unknown、Multicast）流量时，VTEP会将流量复制多份发送到头端复制列表中的对端VTEP，从而在Overlay网络中实现泛洪转发的效果。  
![](assets/datacom-hcie-13/image-023-a73ac50eeb.png)

### 跨子网转发

![](assets/datacom-hcie-13/image-024-9b290856b8.png)

# 基本配置

## VXLAN配置介绍

1. 创建广播域BD。  
   `[Huawei] bridge-domain bd-id`  
   系统视图下创建广播域BD,进入BD视图。ID取值范围为1~16777215。
2. 创建VNI。  
   `[Huawei-bd100] vxlan vni vni-id`  
   BD视图下创建VXLAN网络标识VNI并关联广播域BD。ID取值范围为1~16777215。
3. 创建NVE接口。  
   `[Huawei] interface nve nve-number`  
   创建NVE接口,并进入NVE接口视图。一般情况下NVE接口编号有且仅为1。  
   4.配置源VTEP的IP地址。  
   `[Huawei-Nve1] source ip-address`  
   配置源端VTEP的IP地址。推荐使用Loopback接口的地址。  
   5.配置头端复制列表。  
   `[Huawei-Nve1] vni vni-id head-end peer-list ip-address`  
   NVE视图下配置VNI指定多个远端VTEP的IP地址建立头端复制列表。本端NVE将根据此列表复制并转发报文。  
   6.配置业务接入(子接口接入方式)。  
   `[Huawei-GE1/0/1.1] encapsulation { dot1q [ vid low-vid [ to high-vid ] ] | default | untag | qinq [ vid id ]}`  
   二层子接口视图下配置流封装类型,实现不同二层子接口接入不同的数据报文。
4. 配置业务接入点(VLAN接入方式)。  
   `[Huawei-bd100] I2 binding vlan vlan-id`  
   BD视图下配置。全局VLAN绑定到广播域BD前,请确保全局VLAN已经创建和相关接口已加入该VLAN。
5. 配置三层网关。  
   `[Huawei] interface vbdif bd-id`  
   系统视图下创建VBDIF接口,并进入VBDIF接口视图后续配置网关IP地址。

## 配置案例：同子网互访

![](assets/datacom-hcie-13/image-025-c91a289639.png)  
SW1 配置如下

```
[SW1] bridge-domain 100
[SW1-bd100] vxlan vni 10000
```

```
[SW1] interface Nve 1
[SW1-Nve1] source 1.1.1.1
[SW1-Nve1] vni 10000 head-end peer-list 2.2.2.2
```

SW2 配置如下：

```
[SW2] bridge-domain 100
[SW2-bd100] vxlan vni 10000
```

```
[SW2] interface Nve 1
[SW2-Nve1] source 2.2.2.2
[SW2-Nve1] vni 10000 head-end peer-list 1.1.1.1
```

![](assets/datacom-hcie-13/image-026-b0d475fcf0.png)  
SW1配置如下：

```
[SW1] interface GigabitEthernet 1/0/1.1 mode l2
[SW1-GigabitEthernet1/0/1.1] encapsulation untag
[SW1-GigabitEthernet1/0/1.1] bridge-domain 100
[SW1] interface GigabitEthernet 1/0/2.1 mode l2
[SW1-GigabitEthernet1/0/2.1] encapsulation untag
[SW1-GigabitEthernet1/0/2.1] bridge-domain 100
```

SW2配置如下：

```
[SW2] bridge-domain 100
[SW2-bd100] l2 binding vlan 1
```

## 配置案例：不同子网互访 (集中式网关)

![](assets/datacom-hcie-13/image-027-022b46fff5.png)  
SW1 配置如下：

```
[SW1] bridge-domain 100
[SW1-bd100] vxlan vni 10000
```

```
[SW1] interface Nve 1
[SW1-Nve1] source 1.1.1.1
[SW1-Nve1] vni 10000 head-end peer-list 3.3.3.3
```

![](assets/datacom-hcie-13/image-028-8fe5cd4955.png)  
SW2 配置如下：

```
[SW2] bridge-domain 200
[SW2-bd100] vxlan vni 20000
```

```
[SW2] interface Nve 1
[SW2-Nve1] source 2.2.2.2
[SW2-Nve1] vni 20000 head-end peer-list 3.3.3.3
```

![](assets/datacom-hcie-13/image-029-1d88d158c1.png)  
SW1 配置如下：

```
[SW1] interface GigabitEthernet 1/0/1.1 mode l2
[SW1-GigabitEthernet1/0/1.1] encapsulation untag
[SW1-GigabitEthernet1/0/1.1] bridge-domain 100
```

SW2 配置如下：

```
[SW2] interface GigabitEthernet 1/0/1.1 mode l2
[SW2-GigabitEthernet1/0/1.1] encapsulation untag
[SW2-GigabitEthernet1/0/1.1] bridge-domain 200
```

![](assets/datacom-hcie-13/image-030-5913ba5d41.png)  
SW3 配置如下：

```
[SW3] bridge-domain 100
[SW3-bd100] vxlan vni 10000
```

```
[SW3] bridge-domain 200
[SW3-bd200] vxlan vni 20000
```

```
[SW3] interface Nve 1
[SW3-Nve1] source 3.3.3.3
[SW3-Nve1] vni 10000 head-end peer-list 1.1.1.1
[SW3-Nve1] vni 20000 head-end peer-list 2.2.2.2
```

```
[SW3] interface Vbdif100
[SW3-Vbdif100] ip address 192.168.1.1 24
```

```
[SW3] interface Vbdif200
[SW3-Vbdif200] ip address 192.168.2.1 24
```

# BGP EVPN

## 基本概念

### 使用BGP EVPN作为控制面协议

![](assets/datacom-hcie-13/image-031-b8828d001b.png)

### BGP EVPN概述

BGP EVPN通过扩展BGP协议新定义了几种BGP EVPN路由（在MP_REACH_NLRI属性中新定义了几种NLRI，称作EVPN NLRI）。  
这些BGP EVPN路由可以用于传递VTEP地址和主机信息，因此BGP EVPN应用于VXLAN网络中，可以使VTEP发现和主机信息学习从数据平面转移到控制平面。  
![](assets/datacom-hcie-13/image-032-be3f874284.png)  
Type 2路由（MAC/IP路由）：用于主机MAC地址/ARP/IP路由通告。  
Type 3路由（Inclusive Multicast路由）：用于传递二层VNI和VTEP IP地址信息，实现VTEP的自动发现和VXLAN隧道的动态建立，实现BUM报文转发。  
Type 5路由（IP前缀路由）：用于主机MAC地址/ARP/IP路由通告，外部网络路由通告。

### EVPN NLRI

EVPN NLRI通过路径属性MP_REACH_NLRI携带，地址族标识符（AFI）为25，代表L2VPN，子地址族标识符（SAFI）为70。  
![](assets/datacom-hcie-13/image-033-c1499060b3.png)

### Extended Community

BGP EVPN与MPLS VPN类似，为了控制路由的发送、接收，BGP EVPN同样存在VPN实例的概念（EVPN实例），与传统的IP VPN实例相同，EVPN实例存在RD和RT值，传递路由时使用扩展团体属性携带EVPN实例RT值。  
除了RT值之外，为了支持一些特性，BGP EVPN在扩展团体属性中增加了一些新子类型：MAC Mobility、EVPN Router’s MAC Extended Community，后续我们会进行详细介绍。  
![](assets/datacom-hcie-13/image-034-37dbf3a2ac.png)

### EVPN VPN-Instance

EVPN实例与BD进行绑定，BD下的MAC地址表项会通过BGP EVPN路由进行传递，在传递时会携带BD绑定的EVPN实例ERT值，对端收到之后对比本地EVPN实例的IRT值，将EVPN路由放入对应的EVPN实例路由表，同时解析EVPN路由表获取MAC地址表项，放入本端与该EVPN实例绑定的BD的MAC地址表中。  
![](assets/datacom-hcie-13/image-035-cb8dfe9e6f.png)

## BGP EVPN路由

### Type 2路由

#### Type 2类路由描述

Type 2路由（MAC/IP路由）：主要用于MAC地址通告、ARP信息通告以及主机IP路由通告。  
![](assets/datacom-hcie-13/image-036-5d06b4656c.png)

在不同场景下，BGP EVPN的Type 2路由携带的内容并不一致。  
![](assets/datacom-hcie-13/image-037-9844602d3f.png)

#### 主机MAC地址通告

本页展示BGP EVPN使用Type 2路由实现MAC地址动态学习。该功能主要用于实现VXLAN同子网互访。  
![](assets/datacom-hcie-13/image-038-07428961fe.png)

#### 主机ARP通告

本页展示BGP EVPN使用Type 2路由实现主机ARP通告。  
![](assets/datacom-hcie-13/image-039-c98b4f59fb.png)

#### 分布式网关下的跨子网通信

分布式网关组网中VTEP设备既是L2网关，又是L3网关。在该组网下跨子网通信的实现方式并不唯一，根据接收报文的VTEP（Ingress VTEP）处理方式不同，可以划分为：非对称IRB转发（AsymmetricIntegrated Routing and Bridging）、对称IRB转发（Symmetric Integrated Routing and Bridging）。  
![](assets/datacom-hcie-13/image-040-c517ec0d41.png)

#### 非对称IRB转发

非对称IRB转发：Ingress VTEP同时执行L3、L2查表转发，Egress VTEP只需要进行L2查表、转发，因为Ingress、Egress所执行操作不一致，被称为非对称转发。  
![](assets/datacom-hcie-13/image-041-dc294efac1.png)

#### 对称IRB转发

对称IRB转发：Ingress VTEP、Egress VTEP都执行L3查表转发。  
相比较于非对称IRB转发，新增了一个IP VPN实例以及其所绑定的L3 VNI概念（非对称IRB转发时VTEP之间传输的报文其VXLAN头部中VNI值为L2 VNI），VBDIF接口需要绑定IP VPN实例，此时该VBDIF接口的路由学习、数据转发都被限制在该IP VPN实例中，与MPLS VPN类似。  
![](assets/datacom-hcie-13/image-042-6ef6ecbf19.png)

#### EVPN RT、IP VPN RT

新增IP VPN实例之后，BGP EVPN在传递Type 2路由时携带的RT值依旧是EVPN RT值，只是对端收到路由之后的处理行为存在区别：  
检查该路由携带的RT，如果与本端EVPN实例的Import RT相同，则接收该路由。EVPN实例获取到IRB类型路由后，还能提取到其中包含的ARP类型路由，用于主机ARP通告。  
检查该路由携带的RT，如果与本端IP VPN实例的Import RT（EVPN）相同，则接收该路由。然后，VPN实例获取到该路由携带的IRB类型路由，从中提取的主机IP地址、三层VNI，在其路由表中保存主机IP路由，并根据路由的下一跳迭代出接口，最终迭代结果是指向VTEP的VXLAN隧道。  
只有当路由携带的RT值与EVPN IRT、IP VPN IRT（EVPN）都不相同时，该路由才会被丢弃  
![](assets/datacom-hcie-13/image-043-7db236933c.png)

#### 对称IRB转发：主机IP路由通告 (IRB路由)

![](assets/datacom-hcie-13/image-044-5ff33d78fc.png)

#### 对称IRB转发：通信过程

![](assets/datacom-hcie-13/image-045-f68f7718df.png)

### Type 3路由

#### Type 3类路由描述

Type 3路由（Inclusive Multicast路由）：  
该类型路由在VXLAN控制平面中主要用于VTEP的自动发现和VXLAN隧道的动态建立。  
作为BGP EVPN对等体的VTEP，通过Inclusive Multicast路由互相传递二层VNI和VTEP IP地址信息。  
其中，Originating Router's IP Address字段为本端VTEP IP地址，MPLS Label字段为二层VNI。  
![](assets/datacom-hcie-13/image-046-adeed83e63.png)

#### 建立VXLAN隧道

VTEP通过Type 3路由互相传递二层VNI和VTEP IP地址信息。如果对端VTEP IP地址是三层路由可达的，则建立一条到对端的VXLAN隧道。同时，如果对端VNI与本端相同，则创建一个头端复制列表，用于后续BUM报文转发。  
![](assets/datacom-hcie-13/image-047-315febbe46.png)

### Type 5路由

#### Type 5类路由描述

Type 5路由（IP前缀路由）：  
该类型路由的IP Prefix Length和IP Prefix字段既可以携带主机IP地址，也可以携带网段地址。  
当携带主机IP地址时，该类型路由在VXLAN控制平面中的作用与IRB类型路由是一样的，主要用于分布式网关场景中的主机IP路由通告。  
当携带网段地址时，通过传递该类型路由，可以实现VXLAN网络中的主机访问外部网络。  
![](assets/datacom-hcie-13/image-048-8846a5e31e.png)

#### 通告IP前缀路由的应用场景

对于VXLAN外部网络，VTEP可以通过Type 5类路由将外部路由通告到整个VXLAN网络中，用于指导VXLAN内部主机访问外部网络。  
![](assets/datacom-hcie-13/image-049-3cb82b5748.png)

## BGP EVPN特性

### ARP广播抑制

BGP EVPN的Type 2路由使得VTEP可以不依赖主机之间的通信过程完成MAC地址表的学习，但是主机间的ARP信息依旧需要在VXLAN Overlay中进行泛洪转发，这会占用大量的网络资源。  
为此可以通过BGP EVPN路由实现ARP广播抑制功能，减少广播流量。  
![](assets/datacom-hcie-13/image-050-c850e3dcd9.png)

### 主机信息收集

ARP广播抑制功能的实现依赖于ARP广播抑制表，该表项的形成依赖于BGP EVPN携带的Type 2路由（IRB路由、主机ARP通告）。  
默认情况下L3网关不会由本地的ARP信息生成BGP EVPN路由，需要手动使能BGP EVPN主机信息收集功能。之后VTEP会依据ARP信息生成IRB路由。  
![](assets/datacom-hcie-13/image-051-a765d19a26.png)

### 本地ARP代理

全网开启BGP EVPN主机信息收集功能之后，L3网关上将学习到全部主机的32位主机路由，这使得L3网关在转发属于同一个BD之间的流量时完全可以依赖主机路由进行三层IRB对称转发。  
为此可以在L3网关的VBDIF接口上开启本地ARP代理，VBDIF接口会响应下连主机对同网段IP地址的ARP请求，之后对该同网段IP的访问可以由L3网关进行三层转发完成。  
![](assets/datacom-hcie-13/image-052-794f75836e.png)  
![](assets/datacom-hcie-13/image-053-a64ff35350.png)

### 分布式网关

在开启本地代理ARP的场景下，VTEP只需要维护本地的ARP表项，其他VTEP通过BGP EVPN路由传递的ARP信息在转发时并不会被用到，此时VTEP无需维护从其他VTEP学习到的ARP表项。  
开启分布式网关之后，VTEP只处理收到的用户侧主机发送的ARP报文，删除已经学到的网络侧的ARP表项。  
![](assets/datacom-hcie-13/image-054-77d3c40c6d.png)

### MAC Mobility

MAC Mobility扩展属性用于当一个主机/VM从一个VTEP启动到另外一个VTEP之下时，对外宣告该主机的位置移动。  
![](assets/datacom-hcie-13/image-055-2bab65131c.png)  
![](assets/datacom-hcie-13/image-056-a0f1cc5315.png)

# 园区网络虚拟化

![](assets/datacom-hcie-13/image-057-53aa0741f5.png)

## 架构概述：网络节点

![](assets/datacom-hcie-13/image-058-6ac0e59bbc.png)  
防火墙（Firewall）节点：部署L4~L7安全策略时需该节点。可旁挂部署，或部署在园区出口处。  
边界网关（Border）节点：用于实现Fabric和外部网络之间的互联互通。一般为核心交换机。  
边缘（Edge）节点：Fabric边缘设备，用于连接用户侧设备及Fabric。有线用户的数据从边缘节点进入VXLAN封装。  
透传（Transparent）节点：Fabric的透传节点，无需支持VXLAN。  
接入节点：也被称为扩展（Extended）节点，这是有线用户的接入节点，该节点为可选节点。用户可以从这里接入网络，接入节点无需支持VXLAN。  
AP：无线接入节点，用户从这里接入无线网络，并最终接入Fabric。

## Underlay和Fabric

![](assets/datacom-hcie-13/image-059-7c4ac94247.png)

## Overlay

![](assets/datacom-hcie-13/image-060-da3f1f0094.png)

## 什么是VN

![](assets/datacom-hcie-13/image-061-c1f42c4d57.png)  
使用VXLAN能够在Underlay网络上构建若干个VN（Virtual Network，虚拟网络，通过VXLAN VNI+IP VPN-Instance隔离实现）。  
VN被视为Overlay网络。  
每个虚拟网络的业务数据在Fabric内都通过VXLAN进行封装，以便实现转发面的隔离；控制面使用的协议是BGP EVPN，该协议用于构建VXLAN隧道、交互Overlay路由信息。每个VN都包含如下参数：  
网络服务资源（DHCP服务器、第三方RADIUS/Portal服务器等）。  
外部网络（可选）。  
用户IP地址段、VLAN及网关地址。  
有线接入端口和（或）无线接入点。  
其他参数

### 创建VN

![](assets/datacom-hcie-13/image-062-3e3550ed44.png)

## 典型案例分析：需求

![](assets/datacom-hcie-13/image-063-04dfbb39b7.png)  
Fabric需求：  
基于物理网络构建一个Fabric。  
采用分布式网关方案。  
VN需求：  
创建2个VN，分别为办公（OA）及研发（RD）。  
缺省时，2个VN完全隔离，VN内可实现同子网、跨子网互访。  
2个VN均可访问FW所连接的外部网络。  
2个VN内的终端均可通过DHCP Server获取IP地址。

## 典型案例分析：Fabric管理

![](assets/datacom-hcie-13/image-064-a36a9786a1.png)  
Fabric创建及配置：  
用户根据业务需求，将物理设备（核心交换机、汇聚交换机及接入交换机）添加到Fabric中。  
用户指定交换机的角色：Border节点及Edge节点。  
iMaster NCE-Campus自动将Border指定为RR，优化网络逻辑架构、BGP对等体关系模型。  
用户预定义2个“外部网络”，用于供2个VN到达外部网络。  
用户定义1个“网络服务资源”，用于后续终端通过该资源（中的DHCP Server）获取IP地址。

![](assets/datacom-hcie-13/image-065-3b05c49258.png)  
Fabric及Underlay网络自动化部署：  
iMaster NCE-Campus根据已发现的物理网络拓扑，结合用户所定义的Fabric网络，自动进行网络编排（用户可选择OSPF多区域或单区域）。  
iMaster NCE-Campus根据网络编排结果将Underlay网络配置自动下发到设备，使得设备之间IP可达。  
iMaster NCE-Campus将Fabric配置自动下发到设备，设备之间建立BGP EVPN对等体关系，完成控制面的准备工作。

## 典型案例分析：VN管理

![](assets/datacom-hcie-13/image-066-5b95143c10.png)  
创建VN：  
用户在iMaster NCE-Campus上分别创建OA及RD虚拟网络，指定虚拟网络的IP网段/VLAN、网关地址、所关联的外部网络及网络服务资源，以及终端接入点位。  
iMaster NCE-Campus将用户意图翻译成配置下发到网络设备上。

## 典型案例分析：隧道建立

![](assets/datacom-hcie-13/image-067-fe59b107cb.png)  
VXLAN隧道自动建立：  
BGP EVPN将用于建立VXLAN的相关信息在对等体之间通告。  
设备之间建立VXLAN隧道，为后续的数据转发做准备。

## 典型案例分析：地址获取

![](assets/datacom-hcie-13/image-068-d67d07d5f8.png)  
地址获取：  
① 销售员工A接入网络，首先完成用户认证，认证成功后，认证点Edge1获得该用户的授权结果，将用户划分到对应VLAN。  
② A发起DHCP请求，该请求到达网关设备Edge1后，Edge1将DHCP请求进行中继，中继报文通过VXLAN隧道转发给Border。  
③ Border将VXLAN解封装，并将DHCP中继报文转发给DHCP Server。  
④ DHCP Server为A分配IP地址。

## 典型案例分析：同子网互访

![](assets/datacom-hcie-13/image-069-ad6457fa41.png)  
相同VN内的同子网互访：  
① 销售员工A与B通过准入认证，接入园区网络。  
② 以销售员工B为例，Edge2将其MAC地址通过BGP更新通告给Border，Border将其反射给Edge1。  
③ Edge1学习到MAC地址AAAA-0000-0002。  
④ 当A发送数据给B时，流量到达Edge1后，Edge1将其执行VXLAN封装，然后转发到Edge2。Edge2进行VXLAN解封装后将数据送达目的地。

## 典型案例分析：跨子网互访

![](assets/datacom-hcie-13/image-070-9e80890d26.png)  
相同VN内的跨子网互访：  
① 销售员工C通过准入认证，接入园区网络。  
② Edge2将其主机路由通过BGP更新通告给Border，Border将其反射给Edge1。  
③ Edge1学习到10.1.20.1/32路由，路由下一跳为2.2.2.2，出接口为VXLAN隧道接口。  
④ 当A发送数据给C时，流量到达Edge1后，Edge1将其执行VXLAN封装，然后转发到Edge2。Edge2进行VXLAN解封装后将数据送达目的地。

## 典型案例分析：访问外部网络

![](assets/datacom-hcie-13/image-071-74e83f1a41.png)  
访问外部网络：  
① 当用户将外部网络（目的网段为1.2.3.0/24）关联到OA虚拟网络后，iMaster NCE-Campus会将上述外部路由重分发到BGP，并通告给Edge1和Edge2。  
② 当A发送数据到1.2.3.0/24时，流量送达Edge1后，由其进行VXLAN封装，然后送至Border，Border将VXLAN解封装，然后将IP报文转发给FW。

> VXLAN使用三层路由网络作为Underlay网络，在其上通过隧道构  
> 建Overlay虚拟网络，可以支持大规模的租户网络。  
> • VXLAN自身并没有定义控制面，为了限制BUM流量的泛洪，需要  
> 借助其余控制层面的协议来优化BUM流量的转发。  
> • BGP EVPN通过扩展BGP协议新定义了几种BGP EVPN路由。这些  
> BGP EVPN路由可以用于传递VTEP地址、主机信息和路由信息，从  
> 而有效帮助VXLAN限制BUM流量的泛洪。
