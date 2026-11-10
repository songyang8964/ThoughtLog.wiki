# Datacom-HCIP-26 华为防火墙技术

目录

- [防火墙概述](#防火墙概述)
  - [为什么需要防火墙？](#为什么需要防火墙)
  - [什么是防火墙？](#什么是防火墙)
  - [防火墙与交换机、路由器功能对比](#防火墙与交换机路由器功能对比)
  - [防火墙与路由器转发流程对比](#防火墙与路由器转发流程对比)
  - [防火墙的典型应用场景](#防火墙的典型应用场景)
  - [防火墙基本概念：安全区域](#防火墙基本概念安全区域)
  - [默认安全区域](#默认安全区域)
  - [区域间（Interzone）示例](#区域间interzone示例)
  - [防火墙基本概念：安全策略](#防火墙基本概念安全策略)
  - [安全策略组成](#安全策略组成)
  - [安全策略的匹配过程](#安全策略的匹配过程)
  - [防火墙基本概念：会话表](#防火墙基本概念会话表)
  - [会话表的创建和包处理过程](#会话表的创建和包处理过程)
  - [会话表的老化时间与长连接](#会话表的老化时间与长连接)
  - [多通道协议在防火墙上的问题](#多通道协议在防火墙上的问题)
  - [多通道协议 – FTP过程详解](#多通道协议--ftp过程详解)
  - [ASPF与Server-map](#aspf与server-map)
  - [ASPF与Server-map示例](#aspf与server-map示例)
  - [Server-map表与简化的包转发过程](#server-map表与简化的包转发过程)
- [防火墙的基础配置](#防火墙的基础配置)
  - [防火墙基础配置 - 接口](#防火墙基础配置---接口)
  - [防火墙基础配置 - 安全区域](#防火墙基础配置---安全区域)
  - [防火墙基础配置 - 安全策略](#防火墙基础配置---安全策略)
  - [防火墙配置案例](#防火墙配置案例)
    - [配置案例 - 接口](#配置案例---接口)
- [配置接口IP地址并允许GE1/0/1的ping业务](#配置接口ip地址并允许ge101的ping业务)
  - - [配置案例 - 安全区域](#配置案例---安全区域)
- [创建安全区域](#创建安全区域)
  - - [配置案例 - 安全策略](#配置案例---安全策略)
- [创建安全策略](#创建安全策略)
  - - [配置案例 - 结果验证](#配置案例---结果验证)
- [查看防火墙会话表](#查看防火墙会话表)

  
“防火墙”一词起源于建筑领域，用来隔离火灾，阻止火势从一个区域蔓延到另一个区域。引入到通信领域，防火墙这一具体设备通常用于两个网络之间有针对性的、逻辑意义上的隔离。这种隔离是选择性的，隔离“火”的蔓延，而又保证“人”可以穿墙而过。这里的“火”是指网络中的各种攻击，而“人”是指正常的通信报文。  
本课程将介绍在通信领域中什么是防火墙，为什么需要防火墙，以及防火墙的基本工作原理和配置。

# 防火墙概述

## 为什么需要防火墙？

![](assets/hcip-26/image-001-ba3215207c.png)  
安全无处不在。路由器和交换机构建了互联互通  
的网络，带来便利的同时也带来了安全隐患。  
例如在网络边界，企业有了如下安全诉求：  
外部网络安全隔离  
内部网络安全管控  
内容安全过滤  
入侵防御  
防病毒

## 什么是防火墙？
**本质也是路由器，比起路由器多了更为丰富的流量控制功能**， 流量控制功能基于**安全策略**这一技术
在通信领域，防火墙是一种安全设备。它用于保护一个网络区域免受来自另一个网络区域的攻击和入侵，通常被应用于网络边界，例如企业互联网出口、企业内部业务边界、数据中心边界等。  
防火墙根据设备形态分为，框式防火墙、盒式防火墙和软件防火墙，支持在云上云下灵活部署。  
![](assets/hcip-26/image-002-8bc70dc7a7.png)

## 防火墙与交换机、路由器功能对比

以园区网为例，交换机作用是接入终端和汇聚内部路由，组建内部互联互通的局域网。  
路由器作用是路由的分发、寻址和转发，构建外部连接网络。  
防火墙作用是流量控制和安全防护，区分和隔离不同安全区域。  
![](assets/hcip-26/image-003-57ea35841b.png)

## 防火墙与路由器转发流程对比

防火墙的转发流程比路由器复杂。以框式设备为例，硬件上除了接口、LPU（Line Processing Unit）、交换网板等外，防火墙还特有SPU（Service Processing Unit），用于实现防火墙的安全功能。  
![](assets/hcip-26/image-004-d6950a604d.png)

## 防火墙的典型应用场景

![](assets/hcip-26/image-005-0653512c97.png)

## 防火墙基本概念：安全区域

![](assets/hcip-26/image-006-e997f71e10.png)  
安全区域（Security Zone），简称为区域（Zone），是防火墙的重要概念。防火墙大部分的安全策略都基于安全区域实施。  
一个安全区域是防火墙若干接口所连网络的集合，一个区域内的用户具有相同的安全属性。

## 默认安全区域

华为防火墙确认已创建四个区域，untrust、dmz、trust和local区域。安全区域有以下特性：  
默认的安全区域不能删除，也不允许修改安全优先级。  
每个Zone都必须设置一个安全优先级（Priority），值越大，则Zone的安全优先级越高。  
用户可根据自己的需求创建自定义的Zone。  
![](assets/hcip-26/image-007-46004493dd.png)

| 区域名称 | 默认安全优先级 |
| --- | --- |
| 非受信区域（untrust） | 低安全级别区域，优先级为5。 |
| 非军事化区域（dmz） | 中等安全级别区域，优先级为50。 |
| 受信区域（trust） | 较高安全级别区域，优先级为85。 |
| 本地区域（local） | Local区域定义的是设备本身，例如设备的接口。Local区域是最高安全级别区域，优先级为100。 |

### 出口安全区（Egress Security Zone）

**定位**：内网与外部不可信网络（Internet/运营商WAN）之间唯一受控边界，功能上对应默认区域模型里的 Untrust 语义（priority 5，最低可信）。

**核心组件**：边界路由器 + 边界防火墙，视规模叠加抗DDoS清洗设备、WAF。

**关键功能**：
- NAT（内网出方向 Source NAT/PAT；对外发布 Server-map）
- 边界路由（与ISP建BGP、默认路由下发、多出口选路）
- 安全检测（IPS/AV/URL过滤/应用识别、威胁情报联动）
- VPN终结（Site-to-Site IPSec、SSL VPN远程接入）
- 出方向管理（QoS、上网行为管理）

**策略方向**：默认拒绝外部主动发起连接；内网主动发起、状态表建立后放行返程流量；对外发布的服务经DMZ二次隔离，不直通内网主机。


### 安全管理区（Security Management Zone）

**定位**：网络/安全设备**管理面**的独立承载区，与业务数据面隔离
**典型承载系统**：
- NMS（iMaster NCE / eSight）
- AAA（RADIUS/TACACS+，设备管理员认证）
- 堡垒机/跳板机（PAM，运维唯一登录入口）
- 日志审计（LogAuditor / SIEM）
- 监控（SNMP Trap采集、Zabbix/Prometheus）
- NTP、配置备份服务器

**访问方向（非对称，这是设计核心）**：
- 生产 → 管理区：仅放行上报类协议（syslog、SNMP Trap、NTP同步）
- 管理区 → 生产：仅允许经堡垒机发起管理会话（SSH/NETCONF/HTTPS），全程审计留痕
- 管理区不直连Internet，特征库升级等走受控代理

**华为防火墙实现**：不属于默认四区域（Local/Trust/DMZ/Untrust），需自定义安全域，单独设置priority，配合域间安全策略实现上述非对称访问控制。


## 区域间（Interzone）示例

流量的源、目的地址决定了互访的区域。本例1中PC访问防火墙的接口的流量实际上是从trust zone到达local  
zone；本例2中PC访问Internet的流量实际上是从trust zone到达untrust zone。  
![](assets/hcip-26/image-008-7e94e552cc.png)

<img width="480" height="350" alt="image" src="https://github.com/user-attachments/assets/d1886ad2-d6d6-4ff8-ad11-106628a8366a" />

「安全区域是绑定在防火墙接口上的安全边界。这里的 PC4 Ping PC1 属于同区域互访（Trust 到 Trust）。由于华为防火墙缺省安全策略是全局阻断（包括同区域内部转发流量），因此必须在防火墙上配置安全策略，放行源区域 Trust 到目的区域 Trust 的流量：
```
security-policy
 rule name trust_to_trust
  source-zone trust
  destination-zone trust
  action permit
```
(注：service-manage ping permit 仅针对防火墙自身接口 IP 生效，对 PC 之间的转发流量无效。)」

「如果这里的 PC4 是 Ping 防火墙本身的接口 IP（即 PC4 的网关），此时流量属于 Trust 到 Local。防火墙默认不会响应管理流量，因此需要在防火墙的 GE 1/0/4 接口视图下执行 service-manage ping permit，或者配置放行 Trust 到 Local 的安全策略。」


## 防火墙基本概念：安全策略
安全策略是控制防火墙对流量转发以及对流量进行内容安全一体化检测的策略。
当防火墙收到流量后，对流量的属性（五元组、用户、时间段等）进行识别，然后与安全策略的条件进行匹配。如果条件匹配，则此流量被执行对应的动作。
- **所有跨zone的流量才会触发安全策略检查**:这是zone最根本的作用，决定"要不要过卡"（高信任度向低信任度区域访问也会触发安全策略,  除非显式配置放通Trust -> untrust）。报文通过建立了会话，回程的应答报文（Untrust→Trust方向）会直接匹配会话表放行，不需要再单独配一条Untrust→Trust的permit规则。 这是状态检测防火墙对于包过滤防火墙的优势
- **同zone内的流量默认直接放通，不查安全策略（除非专门开了域内检查）**。
同区域默认放行指的是防火墙对每一个报文都必须做源区域和目的区域的判定. 源区域看入接口属于哪个zone，目的区域看路由查找/出接口属于哪个zone（如果目的是防火墙自身，则判定为Local区域）。

### 显式配置Trust范围Untrust示例
```
security-policy
 rule name trust_to_untrust
  source-zone trust
  destination-zone untrust
  source-address 192.168.1.0 24
  service http
  action permit
```


## 安全策略组成
安全策略的组成有匹配条件、动作和安全配置文件（可选）。安全配置文件实现内容安全。
安全策略动作如果为“允许”则可配置安全配置文件，如果为“禁止”则可配置反馈报文。

### 基础五元组类

- 源/目的IP地址（source-address / destination-address，可以是单IP、网段、地址组）
- 源/目的zone（source-zone / destination-zone）
- service（协议+目的端口，可以是内置对象、自定义对象、协议直接指定）
- source-port（源端口，单独字段，一般any, 因为客户端发起连接用的是随机临时端口，没法提前指定）

### NGFW特有的维度（老式ACL/包过滤防火墙没有，这是华为USG6000之后统一security-policy框架加的）

- 用户/用户组（对接AD/LDAP，基于身份而不是IP做管控，一个IP换了使用者也能区分）
- 应用（APP识别，基于DPI，能区分同样走443端口的到底是网页浏览还是某个具体App的流量）
- 时间段（time-range，比如只允许上班时间访问某服务）
- URL分类（按网站类别放行/阻断，比如禁止访问社交类网站）
- 地区（region，基于源/目的IP所属的地理位置/国家）

一条规则可以同时叠加这些条件，全部满足才算命中。这也是为什么"安全策略"这个说法比"ACL"更宽泛——ACL严格来说只覆盖前面那组基础五元组，后面这些是华为在NGFW上叠加的应用层/身份层能力

### 常用排错命令
`display security-policy rule all` 查看命中安全策略多少次，用于查看安全策略是否生效 



## 安全策略的匹配过程
当配置多条安全策略规则时，安全策略的匹配按照策略列表的顺序执行，即从策略列表顶端开始逐条向下匹配。如果流量匹配了某个安全策略，将不再进行下一个策略的匹配。
安全策略的配置顺序很重要，需要先配置条件精确的策略，再配置宽泛的策略。

## 防火墙基本概念：会话表

会话表是用来记录TCP、UDP、ICMP等协议连接状态的表项，是防火墙转发报文的重要依据。会话表是缓存一样的存在，如果后续报文五元组（源目IP、源目端口、协议）匹配，那么就转发（五元组相同说明是同一条流量）。注意五元组里不包括源目MAC，因为MAC会逐跳改变。

防火墙采用了基于"状态"的报文控制机制：只对首包就确定一条连接的状态，大量报文直接根据所属连接的状态进行控制，这种机制迅速提高了防火墙的检测和转发效率。设备在转发TCP、UDP和ICMP报文时都需要查询会话表，判断报文所属连接并采取相应处理措施。



### 什么是首包

基于IPV4的单播都可算是首包，代表如下：
- TCP：SYN报文
- ICMP：Echo Request（Ping请求报文，Echo Reply不算首包）
- UDP


### 若会话未命中

```
报文到达 → 查会话表
  ├─ 命中 → 直接按会话转发，不重复过安全策略
  └─ 未命中 → 尝试建会话，需同时满足：
        1. 状态检测门槛（开启限首包类型；关闭放开）
        2. 安全策略放行
        3. 其它准入检查（会话规格上限、攻击防范、黑名单等）
     任一不满足 → 丢弃
```
排障用 `display firewall statistic system discard` 区分丢包原因（Session miss / Policy deny 等）。


## 状态检测开启和关闭的区别

**唯一区别**：关闭后，TCP/ICMP的非首包也具备了创建会话的能力（UDP本来就不受影响，没有变化）。

## 什么时候关闭状态检测

#### 场景一：旁挂模式下非对称路由
- 旁挂模式 + 策略路由(PBR)引流，两侧引流不对称
- 串联/内联部署不会有此问题（唯一出口，去回程必经同一设备）
- 多出口负载分担也可致路径不一致，但成因不同（非旁挂机制，是多条出口链路间路径选择不对称）

#### 场景二：HRP双机热备
- 前提：已部署HRP（无HRP无主备切换概念）
- 根因：`hrp mirror session enable` 同步存在时延/未覆盖全部会话
- 关闭状态检测是兜底手段，非替代方案；根本解法是把HRP会话同步配置到位


![](assets/hcip-26/image-012-0f07058f9a.png)

## 会话表的创建和包处理过程

防火墙状态检测开启情况下，流量的首包会创建会话表项，**后续包**即可直接匹配会话表项。  
![](assets/hcip-26/image-013-47acfae73c.png)
### 什么是后续包
五元组和首包相同， 或者源目和首包镜像（说明是后续报文）

## 会话表的老化时间与长连接

防火墙为各种协议设定了会话老化机制。当一条会话在老化时间内没有被任何报文匹配，则会被从会话表中删除。这种机制可以避免防火墙的设备资源被大量无用、陈旧的会话表项消耗。  
但是对于某些特殊业务中，一条会话的两个连续报文可能间隔时间很长。例如：  
用户通过FTP下载大文件，需要间隔很长时间才会在控制通道继续发送控制报文。  
用户需要查询数据库服务器上的数据，这些查询操作的时间间隔远大于TCP的会话老化时间。  
此时如果其会话表项被删除，则该业务会中断。长连接（Long Link）机制可以给部分连接设定超长的老化时间，有效解决这个问题。

## 多通道协议在防火墙上的问题

"多通道"指的是：完成一次完整的业务通信，不是只用一条TCP/UDP连接搞定，而是拆成多条独立的连接（信道），一条管控制信令，另外一条或几条管实际数据/媒体传输。

如果在防火墙上配置严格的单向安全策略，那么防火墙将只允许业务单方向发起访问。这会导致一些特殊的协议无法工作，例如FTP。  
FTP主动模式传输文件时，首先需要客户端主动向服务器端发起控制连接，然后需要服务器端向客户端发起数据连接。如果设备上配置的安全策略仅允许客户端报文单方向通过，则FTP文件传输不能成功。  

## FTP复习
FTP用两条独立的连接工作，主动/被动模式的区别，就是数据连接由谁发起
**常见情况下，请求的发起端一般用随机端口**

### 两条连接的分工
控制连接：固定用服务器21端口，全程由客户端发起，负责传账号密码，且为明文（所以后来有了SFTP），会话期间一直保持
数据连接：真正传文件/目录列表的通道，端口是动态协商的
### 主动模式（服务器主动发起连接，PORT命令）
- 客户端用随机端口连服务器21端口，建立控制连接
- 客户端在控制连接里发PORT命令，告诉服务器"我这边监听哪个IP:端口，等你来连我"
- 服务器主动从自己的20端口（ftp-data）发起一条新连接，连到客户端刚才说的那个端口

"主动"指的是服务器主动发起数据连接。问题在于：客户端一般在内网/NAT/防火墙后面，服务器这条主动发起、无中生有的入站连接，十有八九会被客户端侧的防火墙拦下来

### 被动模式（服务器被动，PASV命令）
- 客户端连服务器21端口，建立控制连接
- 客户端发PASV命令，请求服务器进入被动模式
- 服务器随机开一个高位端口监听，告诉客户端"我在这个IP:端口等你"
客户端主动从自己的随机端口发起数据连接，连到服务器刚才说的那个端口

![](assets/hcip-26/image-014-06485fb973.png)

## 多通道协议 – FTP过程详解

![](assets/hcip-26/image-015-2e18ca0d30.png)
### 问题本质
- 控制连接：客户端随机端口→服务器21，方向为"内→外"，命中常规安全策略放行；返向报文匹配会话表，无难度。
- 数据连接：服务器20端口→客户端协商端口yyyy，方向与控制连接相反，相当于"服务器主动访问客户端"。

数据连接首包是 server(1.1.2:20)→client(1.2:yyyy)：

- 源端口是20，不是21——跟控制连接的会话表项对不上。
- 目的端口是yyyy，是协商出来的随机端口，会话表里也没有这个端口的任何记录。

结果：这个包在会话表里找不到匹配项，被当成一条全新的、外部主动发起的连接，直接走默认安全策略（外网→内网默认拒绝）

## ASPF与Server-map

### 定义
- ASPF：Application Specific Packet Filter，基于状态的应用层报文过滤功能。
- 作用：检测报文应用层信息（如PORT命令），动态放开对应访问规则——即生成Server-map表项。
### Server-map表
- 本质：简化版会话表，记录连接状态信息，但字段/内容比会话表简单。
- 生成时机：真实数据流量到达前，由ASPF解析控制连接应用层内容后预先生成。
- 作用流程：数据流量到达防火墙 → 命中Server-map → 防火墙依据Server-map生成正式会话表 → 转发。
### 关系梳理
- 会话表：基于真实流量首包动态生成，五元组匹配。
- Server-map表：基于应用层协商内容预先生成，为后续未知的数据连接"预留通道"。
- 开启ASPF识别多通道协议（如FTP PORT/PASV），是生成Server-map表的方式之一（非唯一方式）。

## ASPF与Server-map示例

防火墙上配置了ASPF功能后，会检测FTP控制连接中协商的数据连接端口信息，然后生成Server-map表项。Server-map表项包含了FTP控制通道中协商的数据通道的信息。防火墙为命中Server-map表的数据创建会话表。  
![](assets/hcip-26/image-016-86102396a1.png)

## Server-map表与简化的包转发过程

当防火墙接收到一个报文且没有命中会话表时，防火墙进入首包处理流程，查询是否有命中的Server-map表。如果有，则会生成会话表转发报文；如果没有，则执行其他包处理过程, Server-map表优先级高于安全策略，如果Server-map表命中，那么直接绕过安全策略创建会话  
![](assets/hcip-26/image-017-f2c95ec4f4.png)

# 防火墙的基础配置

## 防火墙基础配置 - 接口

1. 创建接口/进入接口视图  
   `[Huawei] interface interface-type interface-number`  
   和交换机、路由器相同,interface命令用来创建接口或进入指定的接口视图。
2. (接口视图)配置接口允许通过的协议  
   `[Huawei-GigabitEthernet0/0/1] service-manage { http | https | ping | ssh | snmp | netconf | telnet | all } { permit | deny }`  
   service-manage命令用来允许或拒绝管理员通过HTTP、HTTPS、Ping、SSH、SNMP、NETCONF以及Telnet访问设备。缺省情况下,接口开启了访问控制管理功能。仅有管理接口下HTTP、HTTPS、Ping权限放开。非管理口所有权限都关闭。此时,即使配置了接口所在安全域允许访问local区域的安全策略,也不能通过该接口访问本地防火墙。

## 防火墙基础配置 - 安全区域

1. 创建安全区域  
   `[Huawei] firewall zone name zone-name [ id id ]`  
   firewall zone name命令用来创建安全区域,并进入安全区域视图。id表示安全区域ID,取值4~99,默认递增。  
   firewall zone命令用来并进入安全区域视图。防火墙默认的四个区域无需创建也不能删除。
2. (安全区域视图)设置安全区域优先级  
   `[Huawei-zone-name] set priority security-priority`  
   优先级取值范围为1~100,全局唯一,值越大优先级越高。系统默认的安全区域不能被删除,优先级也无法被重新配置或者删除。
3. (安全区域视图)添加接口到安全区域  
   `[Huawei-zone-name] add interface interface-type { interface-number | interface-number.subinterface-number }`  
   安全区域在使用时需要与防火墙的特定接口相关联,即需要将接口加入到安全区域。该接口既可以是物理接口,也可以是逻辑接口。

## 防火墙基础配置 - 安全策略

1. 进入安全策略视图  
   `[Huawei] security-policy`  
   安全策略规则的创建、复制、移动和重命名都在此视图下完成。
2. (安全策略视图)创建规则  
   `[Huawei-policy-security] rule name rule-name`  
   rule name命令用来创建安全策略规则,并进入安全策略规则视图。
3. (安全策略规则视图)配置安全策略规则的源安全区域  
   `[Huawei-policy-security-rule-name] source-zone { zone-name &<1-6> | any }`  
   命令中zone-name必须为系统已经存在的安全区域名称。安全策略规则一次最多添加或删除6个安全区域。
4. (安全策略规则视图)配置安全策略规则的目的安全区域  
   `[Huawei-policy-security-rule-name] destination-zone { zone-name &<1-6> | any }`  
   5.(安全策略规则视图)配置安全策略规则的源IP地址  
   `[Huawei-policy-security-rule-name] source-address ipv4-address { ipv4-mask-length | mask mask-address}`  
   命令中mask-address使用反掩码。  
   6.(安全策略规则视图)配置安全策略规则的目的IP地址  
   `[Huawei-policy-security-rule-name] destination-address ipv4-address { ipv4-mask-length | mask mask-address}`  
   命令中mask-address使用反掩码。  
   7.(安全策略规则视图)配置服务  
   `[Huawei] service { service-name &<1-6> / any }`  
   service命令用来配置服务,例如service protocol命令用来在安全策略中直接引用TCP/UDP/SCTP端口或IP层协议。  
   8.(安全策略规则视图)配置安全策略规则的动作  
   `[Huawei] action { permit | deny }`  
   防火墙默认的动作为deny。

## 防火墙配置案例

案例描述：  
防火墙将网络隔离为三个安全区域，trust、untrust和OM，其中OM区域优先级为95。现有需求如下：  
允许防火墙接口GE1/0/1响应Ping请求。  
允许OM区域ICMP流量访问untrust区域  
![](assets/hcip-26/image-018-ee8cd64c78.png)

### 配置案例 - 接口

任务列表：  
根据规划，配置防火墙接口IP地址。  
允许GE1/0/1响应Ping服务。

# 配置接口IP地址并允许GE1/0/1的ping业务

```
[FW] interface GigabitEthernet 1/0/1
[FW-GigabitEthernet1/0/1] ip address 1.1.1.1 24
[FW-GigabitEthernet1/0/1] service-manage ping permit
[FW-GigabitEthernet1/0/1] interface GigabitEthernet 1/0/2
[FW-GigabitEthernet1/0/2] ip address 2.2.2.1 24
[FW-GigabitEthernet1/0/2] interface GigabitEthernet 1/0/3
[FW-GigabitEthernet1/0/3] ip address 3.3.3.1 24
```

### 配置案例 - 安全区域

任务列表：  
防火墙新建安全区域“OM”，其优先级为95。  
将接口划分入规划的安全区域。

# 创建安全区域

```
[FW] firewall zone name OM
[FW-zone-OM] set priority 95
[FW-zone-OM] quit
#将接口添加到安全区域：
[FW] firewall zone trust
[FW-zone-trust] add interface GigabitEthernet 1/0/1
[FW] firewall zone OM
[FW-zone-OM] add interface GigabitEthernet 1/0/2
[FW] firewall zone untrust
[FW-zone-untrust] add interface GigabitEthernet 1/0/3
```

### 配置案例 - 安全策略

任务列表：  
创建安全策略R1  
配置安全策略规则，配置源目的区域、业务类型和行为。

# 创建安全策略

```
[FW-policy-security] rule name R1
[FW-policy-security-rule-R1] source-zone OM
[FW-policy-security-rule-R1] destination-zone untrust
[FW-policy-security-rule-R1] service icmp
[FW-policy-security-rule-R1] action permit
```

### 配置案例 - 结果验证

1. Trust区域内PC向防火墙GE1/0/1接口发起ping测试。

# 查看防火墙会话表

```
[FW]display firewall session table
2020-03-11 10:31:21.010
Current Total Sessions : 4
icmp VPN: public --> public 1.1.1.2:14265 --> 1.1.1.1:2048
icmp VPN: public --> public 1.1.1.2:15289 --> 1.1.1.1:2048
icmp VPN: public --> public 1.1.1.2:14777 --> 1.1.1.1:2048
icmp VPN: public --> public 1.1.1.2:15033 --> 1.1.1.1:2048
```

2. OM区域2.2.2.2向untrust区域3.3.3.2发起ping测试。


```
[FW]display firewall session table
2020-03-11 10:30:15.150
Current Total Sessions : 4
icmp VPN: public --> public 2.2.2.2:63928 --> 3.3.3.2:2048
icmp VPN: public --> public 2.2.2.2:63672 --> 3.3.3.2:2048
icmp VPN: public --> public 2.2.2.2:63416 --> 3.3.3.2:2048
icmp VPN: public --> public 2.2.2.2:62904 --> 3.3.3.2:2048
```
