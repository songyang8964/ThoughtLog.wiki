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
- [VRRP上下行不同步问题与解决方案](#VRRP上下行不同步问题与解决方案)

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

### 免费ARP与VRRP
正常ARP请求问的是"别人的IP对应哪个MAC"；免费ARP特殊在源IP=目的IP=自己的IP，本质是设备主动向全网广播"这个IP现在归我"。

报文特征：源IP=目的IP=（虚拟）IP，源MAC=（虚拟）MAC，目的MAC为广播地址FF:FF:FF:FF:FF:FF。

作用：

- 检测IP冲突：广播出去后如果有设备应答，说明该IP已被占用。
- 更新全网设备ARP缓存：即使没冲突，同网段所有设备收到后也会主动刷新/新增自己ARP表里对应的记录。

一般IPV4里设备获取新IP都会发送免费ARP（DHCP获取到新地址后, 静态配置IP生效时, 网卡up、接口重启, 主备切换、故障恢复后）

VRRP完成主备选举（或切换）后，新Master会立即发送免费ARP报文，将虚拟MAC地址通告给同网段设备。

**在VRRP场景下的作用：**

更新交换机MAC地址表，将虚拟MAC对应的转发端口切换至新Master所在端口。
**顺带**更新终端主机ARP缓存表，使其立即将发往虚拟IP的流量导向新Master，无需等待ARP表项自然老化（通常为分钟级）。

为什么是顺带？因为VRRP Advertisement报文本身也可完成上述更新（其源MAC同样是虚拟MAC）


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


### 普通VRRP的局限

普通VRRP只建**一个虚拟路由器（一个VRID）**：

- 一台设备是Master，负责转发所有流量
- 另一台是Backup，平时什么都不干，纯粹是"备胎"
- 全网所有PC的网关只能指向同一个虚拟IP

**痛点**：Backup那条链路的带宽完全浪费，两台路由器的物理链路利用率不对等。

思考一下：如果我们能让两台设备**都有机会当Master**，是不是就能把流量分摊到两条链路上？

这就是VRRP负载分担要解决的问题。



### 第二步：核心思路——建两个VRID，角色互换

思路很简单：**创建两个VRRP组，让两台路由器在不同组里身份互换**。

| | VRID 1 | VRID 2 |
|---|---|---|
| Virtual IP | 192.168.1.254 | 192.168.1.251 |
| R1 | Priority 200 → **Master** | Priority 100 → Backup |
| R2 | Priority 100 → Backup | Priority 200 → **Master** |

**记住VRRP的基本选主规则**：优先级（Priority）越高，越优先当选Master（默认优先级100）。

这里的关键动作就是：把R1和R2在两个组里的优先级**故意对调**。这样：
- VRID1里R1赢，R1当家
- VRID2里R2赢，R2当家

两台设备都当上了Master，谁也不闲着。


### 第三步：给不同PC分配不同网关，实现分流

光有两个VRID还不够，还需要**在终端侧做文章**：让不同的PC使用不同的网关IP。

```
PC1 (192.168.1.1)  网关 → 192.168.1.254 (VRID1的VIP) → 走R1
PC2 (192.168.1.2)  网关 → 192.168.1.254 (VRID1的VIP) → 走R1
PC3 (192.168.1.3)  网关 → 192.168.1.251 (VRID2的VIP) → 走R2
```

**理解要点**：这不是VRRP协议自动做流量哈希/ECMP，而是**通过手工配置终端网关的差异**，人为把流量导向不同的物理路由器。VRRP在这里只负责保证每个网关IP背后有一台"活着的"设备顶着。


### 第四步：配置命令怎么写

以R1为例（同一接口下配置两个VRID）：

```
interface GigabitEthernet0/0/1
 ip address 192.168.1.253 255.255.255.0
 vrrp vrid 1 virtual-ip 192.168.1.254
 vrrp vrid 1 priority 200
 vrrp vrid 2 virtual-ip 192.168.1.251
 vrrp vrid 2 priority 100
```

R2上把两个vrid的priority对调（vrid 1配100，vrid 2配200）即可。

**配置细节提醒**：
- 两个VRID必须配在**同一个物理接口**下（因为两台路由器都通过同一条链路连到SW）
- 每个VRID是独立的FSM（有限状态机），选举过程互不干扰
- 抢占模式（preempt）默认开启，实际项目中可以调整delay time，避免链路抖动导致频繁切换Master


### 第五步：故障场景推演（HCIP高频考点）

**假设R1挂了，会发生什么？**

1. VRID1失去Master → R2（优先级100）顶上，成为VRID1新Master
2. 此时PC1、PC2的流量（原本走R1）全部切到R2转发
3. VRID2本来就是R2当Master，不受影响

**结果**：流量不会中断，但全部收敛到R2一台设备上，**负载分担效果消失，退化成单路径转发**。

这也是这套方案的本质局限——**负载分担只在两台设备都健康时才成立**，单点故障后就是普通主备了。



## VRRP监视上行端口

![](assets/datacom-hcip-05/image-016-38ec43334c.png)


### 第一步：先看一个"看似正常，其实已经瘫痪"的场景

拓扑关系：R1、R2分别通过GE0/0/1连到各自的上行路由器再到Internet；同时R1、R2又各自接一根线到下面的交换机SW，PC也接在SW上。**R1和R2之间没有直连线**，两者的VRRP报文交互，走的是"R1→SW→R2"这条路径，本质上是共享同一个LAN网段。

R1是VRRP Master，R2是Backup。VRRP的Master会周期性（默认1秒一次）发送**VRRP Advertisement（组播通告报文，目的地址224.0.0.18）**，报文经SW转发，走的和PC通信一样的共享LAN链路，只是报文类型不同。

**现在假设R1的上行链路（GE0/0/1，通往Internet的那一段）断了**，但R1、R2之间经SW交换Advertisement报文的那条链路完全正常。

问题来了：R1还能正常收发VRRP Advertisement，它并**不知道自己已经无法访问Internet了**。普通VRRP没有能力感知上行链路的状态，所以R1会**继续认为自己是健康的Master**，继续被PC当作网关使用。

**结果**：PC发往Internet的流量全部走到R1，但R1的上行口已经断了 → 流量到R1这里形成**黑洞（Blackhole）**。R2虽然上行链路完全正常，却因为是Backup而闲置着，帮不上忙。

这就是VRRP Track要解决的问题：**VRRP报文交互正常≠业务通路正常**。


### 第二步：VRRP Track的核心思路

思路很直接：**让VRRP设备主动去监视自己的上行接口状态，一旦发现上行接口/链路故障，就主动调低自己的VRRP优先级**。

- R1监视自己的上行口GE0/0/1
- 一旦GE0/0/1状态变为Down，R1立刻**主动降低**自己的VRRP优先级
- R1优先级一旦低于R2，重新触发VRRP选举，**R2通过选举升级为新Master**
- 因为R2的上行链路是好的，流量切到R2之后可以正常转发，黑洞消失


### 第三步：配置命令怎么写

以R1为例（R1正常时优先级200，R2优先级100）：

```
interface GigabitEthernet0/0/2      # 面向SW/LAN侧的接口，配置VRRP
 vrrp vrid 1 virtual-ip 192.168.1.254
 vrrp vrid 1 priority 200
 vrrp vrid 1 track interface GigabitEthernet0/0/1 reduced 110
```

**参数解读**：
- `track interface GigabitEthernet0/0/1`：监视GE0/0/1这个上行接口的状态
- `reduced 110`：一旦GE0/0/1 Down，本设备VRRP优先级降低110

**这里有个容易踩的坑**：降多少必须算清楚，降低后的优先级要**低于对端优先级**，选举结果才会真正切换。

```
R1原优先级 200，降110 → 变成90
R2优先级 100
90 < 100 → R2当选新Master，切换成功
```

如果`reduced`值配小了（比如只降30，200-30=170，仍然大于R2的100），R1即使上行断了，也会继续当Master，Track就等于白配了。**


### 第四步：故障切换全过程推演

| 阶段 | R1状态 | R2状态 | 谁在转发 | 是否有黑洞 |
|---|---|---|---|---|
| 正常时 | Master | Backup | R1 | 无 |
| GE0/0/1故障（无Track） | 仍是Master | 仍是Backup | R1（但上行已断） | **有，黑洞** |
| GE0/0/1故障（配置了Track） | 优先级降低，变Backup | 反超，当选新Master | R2 | 无 |
| GE0/0/1恢复（抢占模式开启） | 优先级恢复，抢回Master | 退回Backup | R1 | 无 |

**注意最后一行**：如果开启了抢占（preempt，默认开启），链路恢复后R1会把优先级恢复原值，并重新抢回Master身份。如果链路本身不稳定、反复抖动，会导致Master角色来回切换，实际项目中通常会调大`preempt delay`时间来抑制这种抖动。


### 第五步：和"VRRP负载分担"笔记的关系

这是两个独立的知识点，但经常放在一起考：

| | VRRP负载分担 | VRRP Track监视上行端口 |
|---|---|---|
| 解决什么问题 | 让两台设备都参与转发，提升链路利用率 | 让VRRP感知上行链路故障，避免黑洞 |
| 靠什么实现 | 多个VRID + 终端配不同网关 | 监视接口状态 + 主动调整优先级 |
| 触发条件 | 一直生效（静态分流） | 只有上行链路真的故障时才触发 |
| 关注的链路 | LAN侧（R到SW） | 上行侧（R到Internet方向） |

两者可以叠加使用：比如在负载分担的两个VRID上都配置Track，各自监视自己那一侧的上行链路，进一步提高整网的可靠性。



## VRRP与BFD联动

![](assets/datacom-hcip-05/image-017-045b02efec.png)
### 普通VRRP切换到底多慢

拓扑关系：R1、R2分别通过GE0/0/0接到SW，SW下面接PC1/2/3，R1、R2再分别往上连到Internet。R1接口地址192.168.1.251/24是Master，R2接口地址192.168.1.252/24是Backup。

普通VRRP判断Master是否存活，靠的是Backup能不能收到Master周期发的组播Advertisement报文。默认周期是1秒发一次，Backup如果连续3个周期没收到，才判定Master故障：

```
Master_Down_Interval ≈ 3 × Advertisement_Interval（默认约3秒）
```

也就是说，**Master真的挂了之后，Backup要等大约3秒才会反应过来去接管**。这3秒里，PC发出去的流量全部失败——对一般业务可能感觉不明显，但对语音、金融交易这类要求"秒级不中断"的场景，3秒中断是不可接受的。

这就是VRRP联动BFD要解决的问题：**VRRP自身的故障检测机制太慢**。



### BFD是什么，凭什么快

BFD（Bidirectional Forwarding Detection，双向转发检测）是一个专门做**快速故障检测**的协议，思路很简单：两台设备之间建立一个BFD会话（BFD Session），双方以很短的间隔（可以配到毫秒级，比如10ms）互相发送BFD控制报文，只要连续几个周期（detect-multiplier，比如3～4次）收不到对方的报文，就立刻判定对方或者链路故障。

检测时间大致是：

```
BFD检测时间 ≈ detect-multiplier × 报文发送间隔
```

举例：间隔10ms、乘数3，检测时间大约30ms——比VRRP自身默认的3秒快了近100倍。

图中R1（192.168.1.251）和R2（192.168.1.252）之间画的那条"BFD Session"虚线，就是专门建立在这两台设备**真实接口地址**之间的BFD会话，跟VRRP自己发的Advertisement报文是两码事，两者并行工作。


### 第三步：VRRP与BFD联动的核心思路

思路是**用BFD的快速检测能力，替代VRRP自己那套慢吞吞的检测机制**：

- R1和R2之间建立一个BFD会话，专门监视对端是否可达
- VRRP把自己的状态机和这个BFD会话**绑定**起来
- 一旦BFD会话检测到对端故障（毫秒级），立刻触发VRRP做出反应（比如Backup直接感知Master已经不在了，发起选举变成新Master），**不用再等VRRP自己3秒的超时**

一句话：**BFD负责"快速发现问题"，VRRP负责"发现问题后怎么办"，两者分工协作。**



### 第四步：配置命令怎么写（以R1为例）

```
bfd
 #
 bfd session1 bind peer-ip 192.168.1.252 interface GigabitEthernet0/0/0
  discriminator local 1
  discriminator remote 2
  min-tx-interval 10
  min-rx-interval 10
  detect-multiplier 4
  commit
#
interface GigabitEthernet0/0/0
 ip address 192.168.1.251 255.255.255.0
 vrrp vrid 1 virtual-ip 192.168.1.254
 vrrp vrid 1 priority 200
 vrrp vrid 1 track bfd-session session1 reduced 110
```

**关键点解读**：
- `bfd session1 bind peer-ip ... interface ...`：在R1、R2的真实接口地址之间建立一个BFD会话，`peer-ip`填对端的真实接口IP（不是VRRP的虚拟IP）
- `min-tx-interval` / `min-rx-interval` / `detect-multiplier`：决定检测速度，三者共同决定BFD多久能发现故障
- `vrrp vrid 1 track bfd-session session1 reduced 110`：把VRRP和这个BFD会话绑定，会话Down时降低本机VRRP优先级110

这一行命令跟`track interface`的写法几乎是同一个套路，只是监视对象从"本地物理接口状态"换成了"BFD会话状态"，`reduced`值的计算逻辑（降后必须低于对端优先级）完全一样，不用重新学。



### 第五步：故障切换对比（有无BFD联动的区别）

| | 无BFD联动 | 有BFD联动 |
|---|---|---|
| 检测手段 | 等待3个Advertisement周期超时 | BFD会话毫秒级检测 |
| 检测耗时 | 约3秒 | 约几十毫秒 |
| 故障期间 | PC流量中断约3秒 | 流量中断时间大幅缩短 |
| 适用场景 | 一般业务，对秒级中断不敏感 | 语音、金融交易等要求快速收敛的场景 |


### 理清VRRP的三个进阶特性

| | 负载分担 | Track监视上行端口 | 与BFD联动 |
|---|---|---|---|
| 解决什么问题 | 提升链路利用率 | 感知上行链路故障，避免黑洞 | 加快故障检测速度 |
| 监视对象 | 无（靠多VRID+终端配置） | 本地物理接口状态 | 对端可达性（BFD会话） |
| 检测速度 | 不涉及 | 接口状态变化，基本实时 | 可配到毫秒级，比接口检测更细粒度 |
| 典型命令 | `vrrp vrid X priority` | `track interface` | `track bfd-session` |

三者可以按需组合：比如同时配置负载分担（提升利用率）+ 各自VRID绑定Track上行口（避免黑洞）+ 联动BFD（加快切换速度），是运营商网络里比较完整的VRRP高可用设计。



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
---


# VRRP上下行不同步问题与解决方案

<img width="680" height="450" alt="r1_r2_dual_vrrp_topology_corrected" src="https://github.com/user-attachments/assets/c3ff2541-40c0-41ac-a6db-9ccd8488d54b" />


R1、R2之间无直连链路，两者分别通过上、下两台共享SW连接：

- 上行：192.1 — 上行SW — R1(192.100)/R2(192.200)，VRRP组1，VIP=192.254
- 下行：R1(10.100)/R2(10.200) — 下行SW — 10.1，VRRP组2，VIP=10.254

正常状态下两组均以R1为Master。

## 故障如何形成黑洞

R1的下行接口（10.100）物理故障：

- **下行方向**：VRRP组2按标准超时机制（约3倍心跳间隔）检测到Master失联，R2自动接管，标准VRRP行为，无需额外配置。
- **上行方向**：VRRP组1和VRRP组2运行在不同接口上，彼此独立选举、互不通信，组1无法感知组2的故障，R1依然是组1的Master。192.1发来的回程报文仍被送到R1，R1的下行接口已断，报文被丢弃——黑洞。

根因：两个VRRP组各自独立选举，不共享状态。

## 核心思路

让一方的故障状态能够影响另一方的选举结果。实现路径分两条：

1. 用探测信号联动（Track家族）
2. 用一个更高层的管理平面统一裁决（VGMP）

以下按方案的适用范围由窄到宽展开。

### 方案一：Track interface — 监控本地接口物理状态

VRRP组1配置track下行接口，下行接口一旦down，主动降低组1在R1上的优先级，触发R2接管组1，上下行角色重新统一。

**局限**：只能判断本地接口是否物理up。若接口本身正常，但中间设备丢包、或路由配置有误导致10.x网络实际不通，track interface无法感知。

### 方案二：探测技术 — BFD与NQA

要覆盖"接口物理正常但实际不通"的情况，需要主动探测目标网络的可达性，而不只看本地接口状态。

BFD和NQA都支持非直连（跨设备）探测：

- BFD：`bfd bind peer-ip <IP>`不绑定本端接口即为多跳（multi-hop）检测，依赖路由表将探测报文送达非直连目标。
- NQA：可配置ICMP/TCP/UDP/HTTP等多种探测类型，目标可以是直连或非直连设备。

两者的差异：

| | BFD | NQA |
|---|---|---|
| 检测速度 | 毫秒级（如10ms一次） | 秒级 |
| 探测内容 | 二元的活着/挂了信号，报文轻量 | 支持多种协议探测，可测时延、抖动、丢包率 |
| 典型场景 | 相邻设备间快速心跳，追求极致切换速度 | 探测非直连目标可达性，配置直观、诊断信息丰富 |

对应本场景：VRRP组1 track一个探测10.1可达性的BFD多跳会话或NQA测试实例均可，选型取决于对切换速度与配置复杂度的取舍。

配置示例（以NQA为例）：

```
nqa test-instance admin test1
 test-type icmp
 destination-address ipv4 10.1
 frequency 2

interface <R1下行接口>
 vrrp vrid 1 track nqa admin test1 reduced 80
```

### Track方案的共同局限

不管track interface、BFD还是NQA，本质都是两个VRRP组互相监控对方。两个组配置量尚可接受；若设备上有多个VRRP组（如防火墙常见的Trust/Untrust/DMZ多区域场景），每组都需要track其余所有组，配置量随组数呈平方级增长，维护成本高、容易漏配。

### 方案三：VGMP — 统一管理平面

VGMP（VRRP Group Management Protocol）是华为的私有协议，**专用于防火墙（USG系列）双机热备场景**，普通路由器/交换机不支持此功能。

核心机制：把设备上所有运行VRRP的接口统一收编进一个VGMP组，由该组统一裁决整台设备是Active还是Standby，裁决结果强制传导给所有下辖VRRP组：

- VGMP组为Active → 下辖所有VRRP备份组统一置为Master
- VGMP组为Standby → 下辖所有VRRP备份组统一置为Backup

不管设备上有多少个VRRP组，只需维护VGMP这一套裁决机制的状态，从根本上避免上下行不同步。

**VGMP组结构**：每台设备预置两个VGMP组——Active组（缺省优先级65001）和Standby组（缺省优先级65000）。

- 主备模式：主用设备只启用Active组，备用设备只启用Standby组，一台设备整体为主，另一台整体为备。
- 负载分担模式：两台设备同时启用Active组和Standby组，各自的Active组与对端的Standby组配对，形成两组独立的主备关系，实现流量在两台设备间分担。

**关键机制**：
- 引入VGMP后，VRRP自身的优先级机制失效，Master/Backup角色完全由所属VGMP组的优先级决定，不再由VRRP各自比较优先级选举。
- VGMP组内任一VRRP接口故障，VGMP组优先级立即降低2，触发与对端重新协商。
- 两台设备通过心跳口互发VGMP报文协商Active/Standby状态。
- VGMP自身也有抢占机制（默认开启，抢占延迟60秒），原故障设备恢复后是否抢回主用角色由此控制，与VRRP自身的抢占无关。

VGMP只解决"谁是主、谁是备"的判定问题，备用设备要具备无缝接管能力还需HRP协议配合，两者通常共享同一条心跳链路。

### 会话状态同步：为什么VGMP还不够，需要HRP

**具体故障场景**：R1（此时是防火墙）是Active，承担所有转发。某条TCP连接的首包（如三次握手SYN）经过R1，R1据此建立会话表项。之后R1整机故障，VGMP感知后触发切换，R2成为新Active，开始转发流量。

**如果没有状态同步**：R2上不存在这条连接对应的会话表项。防火墙是有状态设备，默认只根据首包（如TCP SYN）创建新会话，后续报文必须匹配已有会话才放行。这条连接后续的报文到达R2时找不到匹配会话，会被丢弃——现有连接中断，客户端必须重新发起连接（新的SYN报文会在R2上创建新会话，之后恢复正常）。切换本身VGMP已经能做到，但"旧连接是否还能接着用"是另一个独立问题，这正是HRP要解决的。

**HRP（Huawei Redundancy Protocol，华为私有协议）** 负责将Active设备上的动态状态实时同步到Standby设备，通过两类报文完成：

- **心跳报文**：周期性发送，让备设备知道对端处于活动状态；连续多次收不到，判定对端整机故障。
- **数据报文**：按同步时机分两类
  - 状态信息（周期性同步）：会话表（TCP/UDP连接）、Server-Map表（NAT映射关系）、部分动态协商结果（如IPSec SA）。同步依赖后台扫描线程定期处理，不是逐包实时推送。
  - 配置信息（立即同步）：安全策略、NAT策略等。命令一旦在主设备上配置，会直接备份到备设备。

这样切换发生时，Standby设备上已有完整的会话表副本，能直接继续处理原有连接的后续报文，不需要客户端重新发起连接，实现真正的业务不中断。

**不会同步的内容**：
- 静态路由、策略路由：默认不参与自动同步，需手动执行`hrp auto-sync config static-route`才会同步。原因：静态路由常是两台设备之间刻意配置为不同的部分——例如双出口场景下两台设备各自接不同运营商线路，若默认强制同步会覆盖掉这种有意设计的路径冗余。若两台设备拓扑对称（如本笔记场景，共用同一上行/下行SW，下一跳理应一致），可以手动开启此同步。
- 接口配置（如接口IP地址）：不能同步。两台设备的业务接口本身必须配置不同的真实IP，这是VRRP能正常工作的前提；若接口配置也被同步，两台设备的接口IP会被强制变成一致，直接冲突。
- 调试（debug）类命令：诊断用的临时命令，不属于需要两端保持一致的配置范畴。

## 方案选型

- 仅2个VRRP组、接口物理状态足以反映故障：track interface，配置最简单。
- 需要探测本地接口之外的可达性：BFD或NQA，追求极致切换速度选BFD，追求配置简单和诊断信息丰富选NQA。
- 设备是防火墙、VRRP组数量多、track两两配置维护成本已不可接受：上VGMP。
- 设备是普通路由器/交换机：VGMP不可用，仍需依赖track方案，组数多时需接受配置量增加。

关于VRRP和VGMP及防火墙高级特性的内容，猛击另一篇博文：[Datacom-HCIE-17 网络安全技术（二） 防火墙高级特性](Datacom-HCIE-17-%E7%BD%91%E7%BB%9C%E5%AE%89%E5%85%A8%E6%8A%80%E6%9C%AF%EF%BC%88%E4%BA%8C%EF%BC%89-%E9%98%B2%E7%81%AB%E5%A2%99%E9%AB%98%E7%BA%A7%E7%89%B9%E6%80%A7)

