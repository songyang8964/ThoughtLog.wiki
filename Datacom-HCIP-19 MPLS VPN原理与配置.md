# Datacom-HCIP-19 MPLS VPN原理与配置

目录

- [MPLS VPN基础](#mpls-vpn基础)
  - [从企业站点互联理解VPN](#从企业站点互联理解vpn)
  - [MPLS VPN网络架构](#mpls-vpn网络架构)
  - [MPLS VPN技术架构](#mpls-vpn技术架构)
  - [MPLS VPN常见组网](#mpls-vpn常见组网)
- [MPLS VPN路由交互](#mpls-vpn路由交互)
  - [路由发布的三个阶段](#路由发布的三个阶段)
  - [VRF：在本地隔离客户路由](#vrf在本地隔离客户路由)
  - [RD与VPNv4：区分重叠的路由前缀](#rd与vpnv4区分重叠的路由前缀)
  - [MP-BGP：在PE之间传递VPN路由](#mp-bgp在pe之间传递vpn路由)
  - [RT：控制路由进入哪个VPN实例](#rt控制路由进入哪个vpn实例)
  - [双层标签：分别解决公网运输和私网交付](#双层标签分别解决公网运输和私网交付)
  - [私网路由交叉与隧道迭代](#私网路由交叉与隧道迭代)
  - [MPLS VPN路由交互全过程](#mpls-vpn路由交互全过程)
- [MPLS VPN报文转发](#mpls-vpn报文转发)
  - [CE发送普通IP报文](#ce发送普通ip报文)
  - [入口PE压入双层标签](#入口pe压入双层标签)
  - [P设备处理外层标签](#p设备处理外层标签)
  - [出口PE处理私网标签](#出口pe处理私网标签)
  - [远端CE完成IP转发](#远端ce完成ip转发)
  - [PHP对标签栈的影响](#php对标签栈的影响)
- [MPLS VPN配置与实现](#mpls-vpn配置与实现)
  - [配置案例与数据规划](#配置案例与数据规划)
  - [骨干网IGP配置](#骨干网igp配置)
  - [骨干网MPLS与LDP配置](#骨干网mpls与ldp配置)
  - [PE之间的MP-BGP配置](#pe之间的mp-bgp配置)
  - [骨干网配置验证](#骨干网配置验证)
  - [VPN实例配置](#vpn实例配置)
  - [接口绑定VPN实例](#接口绑定vpn实例)
  - [VPNX通过OSPF交换路由](#vpnx通过ospf交换路由)
  - [VPNY通过EBGP交换路由](#vpny通过ebgp交换路由)
- [MPLS VPN配置验证](#mpls-vpn配置验证)
  - [检查CE的路由学习情况](#检查ce的路由学习情况)
  - [检查VPN路由与双层标签](#检查vpn路由与双层标签)
  - [按路由传播顺序定位问题](#按路由传播顺序定位问题)

企业在不同地点部署网络后，需要让这些网络像处于同一张专用网络中一样互通。如果运营商同时承载多家企业的业务，就还要解决两个问题：不同企业的路由和数据需要隔离，不同企业使用相同私网地址时不能互相干扰。

BGP/MPLS IP VPN把这件事分为两部分：使用BGP在运营商网络中传递客户路由，使用MPLS标签承载客户数据。本文中的“MPLS VPN”均指这种三层VPN，按照“基础模型 → 路由交互 → 报文转发 → 配置与验证”的顺序展开。

# MPLS VPN基础

## 从企业站点互联理解VPN

VPN（Virtual Private Network，虚拟专用网络）是在公共网络中建立的逻辑专用网络。“公共”表示网络基础设施由多个客户共享，“专用”表示各客户的路由和数据按照各自的VPN关系独立处理。

例如，公司A的两个分支需要互通，公司B的两个分支也需要互通。运营商可以让两家公司共用骨干设备和链路，同时给它们提供相互隔离的路由环境。企业不必为每两个分支单独铺设物理专线。

MPLS VPN中的L3VPN（Layer 3 VPN，三层VPN）表示运营商在网络层参与客户路由的交换与转发：企业把站点路由交给运营商边缘设备，运营商再把相应路由传递到其他站点。客户侧仍按熟悉的IP路由方式工作。

这里的隔离由路由实例、路由导入策略和标签转发共同实现。MPLS标签本身不提供报文加密，不能把“专用网络”理解为数据已经经过密码学加密。

## MPLS VPN网络架构

MPLS VPN网络有三类设备：CE、PE和P。它们的区别首先在于设备属于谁、连接谁，以及需要维护哪些信息。

- CE（Customer Edge，用户边缘设备）：位于客户网络边缘，直接连接运营商。CE可以是路由器或交换机，CE一般不需要支持MPLS。
- PE（Provider Edge，运营商边缘设备）：直接连接CE，负责保存客户路由、区分VPN、交换VPN路由，以及为进出骨干网的客户报文处理标签。
- P（Provider，运营商骨干设备）：位于骨干网内部，不直接连接CE。它维护骨干网路由和公网标签信息，不需要维护客户VPN路由。

![MPLS VPN中的CE、PE、P与站点](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-001-p450-architecture.png)

公司A与公司B的站点连接到PE，内部多个P设备提供公共运输网络。一个PE可以接入多个客户，客户隔离需要在PE上完成。

站点（Site）是一组不依赖运营商网络就能在内部实现IP互通的设备。站点按网络连接关系划分，不能仅按地理位置划分。图中的公司A两个网络需要经过运营商才能互通，因此是两个站点；若它们通过自己的链路已经直接互通，站点划分就可能发生变化。

VPN则是按照互访策略组织起来的站点集合。一个站点可以属于多个VPN，是否允许访问某个远端站点由VPN策略决定。

## MPLS VPN技术架构

先把MPLS自身的工作方式补齐。MPLS（Multi-Protocol Label Switching，多协议标签交换）在链路层头部与IP头部之间加入标签头部，设备根据标签信息执行转发。

标签是具有本地意义的短标识。它的值需要结合接收设备的标签表解释，不能把一个标签值当作全网统一的客户编号。设备对标签的基本操作是Push（压入）、Swap（交换）和Pop（弹出）：入口压入标签，中间设备按转发表替换标签，出口或相应节点弹出标签。

LSP（Label Switched Path，标签交换路径）是标签报文经过MPLS网络的路径。动态LSP可以通过LDP（Label Distribution Protocol，标签分发协议）建立：相邻设备交换路由前缀对应的标签绑定，形成逐跳标签转发关系。标签绑定所对应的FEC（Forwarding Equivalence Class，转发等价类）是按相同方式转发的一组报文；本文公网LSP主要关注去往远端PE地址的报文。

MPLS VPN把客户路由与骨干运输分开处理：

| 需要完成的工作 | 使用的机制 | 在本文中的作用 |
| --- | --- | --- |
| 客户与运营商交换路由 | 静态路由、IGP或BGP | CE把站点IPv4路由交给PE，PE把远端站点路由交给CE |
| PE本地隔离客户 | VRF，即VPN实例 | 每个实例维护独立的路由与转发信息 |
| PE之间传递客户路由 | MP-BGP | 传递可区分不同VPN的路由及其私网标签 |
| 骨干网建立IP可达性 | IGP | 让PE、P的骨干接口和PE地址相互可达 |
| 骨干网建立标签运输路径 | MPLS与LDP | 建立到远端PE的公网LSP，承载客户数据 |

IGP（Interior Gateway Protocol，内部网关协议）是同一自治系统内部使用的路由协议。自治系统是采用统一路由管理策略的一组网络。OSPF（Open Shortest Path First，开放最短路径优先）与IS-IS（Intermediate System to Intermediate System，中间系统到中间系统）都是常见IGP，它们交换网络连接状态，并据此计算到目的网段的路径；本文实验使用OSPF。

BGP（Border Gateway Protocol，边界网关协议）用于在对等体之间交换路由，可以按策略组织路由传播；本文稍后说明其多协议扩展MP-BGP。VRF则在下一章结合地址重叠问题展开。

![MPLS VPN各项技术的分工](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-002-p451-technology.png)

左侧CE使用普通路由机制连接PE；PE内部的独立路由环境管理不同客户；上方MP-BGP连接两端PE，底层LDP隧道负责跨越骨干网。图中“隧道”指客户报文通过标签路径穿越公共网络的运输通道。

路由与标签的学习属于控制平面，实际业务报文的查表、封装和发送属于转发平面。把两者区分开，才能理解“PE已经收到VPN路由，业务却仍不能转发”这一现象：路由信息存在，还需要能承载该路由流量的公网LSP。

## MPLS VPN常见组网

按站点的互访关系，常见组网方式有三种：

- Intranet：同一VPN中的站点形成闭合用户群，彼此可以互访，不同VPN之间隔离。
- Extranet：把某个VPN的部分站点资源提供给其他VPN访问，适合共享服务场景。
- Hub&Spoke：设置中心站点Hub和分支站点Spoke，让分支之间的访问经过中心站点，以便集中控制。

![两个客户各自互联的Intranet模型](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-003-p453-intranet.png)

本文采用这个Intranet模型：用户X的站点A、B分别通过CE1、CE3接入；用户Y的站点C、D分别通过CE2、CE4接入。X的站点相互可达，Y的站点相互可达，X与Y之间隔离。

后面的RD、RT、标签与配置都围绕这四个站点展开，不需要先引入复杂的跨运营商组网。

# MPLS VPN路由交互

## 路由发布的三个阶段

让用户X的站点B访问站点A，第一步是让站点B知道站点A的网段如何到达。以站点A的`192.168.1.0/24`为例，路由沿着下面三个阶段传播：

1. CE1把本地站点路由发布给PE1。
2. PE1把路由转换为适合VPN环境传递的形式，通过MP-BGP发布给PE2。
3. PE2把路由交给用户X的CE3，CE3获得去往站点A的普通IPv4路由。

CE与PE可以使用静态路由、OSPF、IS-IS或BGP交换路由。无论采用哪一种，两者之间处理的都是普通IPv4路由。P设备只提供骨干网的运输能力，不参加客户VPN路由的学习。

在前面的拓扑中，用户X站点A与用户Y站点C都使用`192.168.1.0/24`。同一个PE收到相同前缀时，不能把它们放进同一张普通路由表，否则就无法同时表示“用户X的这个网段”和“用户Y的这个网段”。

## VRF：在本地隔离客户路由

VRF（Virtual Routing and Forwarding，虚拟路由转发）又称VPN实例。它在同一台物理设备上建立独立的路由与转发环境，每个实例有自己的路由表和转发表。

PE1为用户X创建VPNX，为用户Y创建VPNY。CE1学来的`192.168.1.0/24`进入VPNX，CE2学来的同一前缀进入VPNY。前缀相同，但它们属于不同的查表环境，因此可以同时存在。

![VPN实例与公网路由表独立保存路由](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-004-p458-vrf.png)

两张VPN路由表分别保存相同目的网段，并指向各自客户接口；公网路由表用于骨干网络。图中的接口号属于原理示意，后面配置实验的接入接口以实验数据规划为准。

PE判断普通IP报文属于哪个VPN，依据的是报文的入接口与VPN实例的绑定关系。来自CE1的报文进入VPNX查表，来自CE2的报文进入VPNY查表。这样，普通IP头部即使没有客户标识，也能在入口PE上获得正确的转发上下文。

可以把VRF理解为同一台PE中的不同“查表房间”：接口决定报文进入哪个房间，房间内的路由决定下一步动作。这个类比只解释本地隔离，不能直接说明路由跨越骨干网后如何被识别；下一步还需要RD与RT。

地址重叠也有边界。两个没有共同站点的VPN可以使用重叠地址；若有共同站点，该站点中的设备不能同时与两个VPN内使用重叠地址的设备互访。共享站点最终仍需要能够明确区分访问对象。

## RD与VPNv4：区分重叠的路由前缀

### RD的作用与格式

VRF的名称只是PE本地配置。PE1上的“VPNX”不能单凭名字就告诉PE2，某条路由属于什么网络；不同PE也可能使用不同实例名称。

RD（Route Distinguisher，路由标识符）解决的是路由前缀重叠问题。PE在IPv4前缀前加上一个8字节的RD，形成可以区分不同地址空间的VPN-IPv4路由。

![RD的字段与常见表示方法](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-005-p459-rd.png)

RD包含类型字段、管理者字段与自定义编号字段。常见写法有两种：

- `100:1`：2字节自治系统号加4字节自定义数字。
- `172.1.1.1:1`：4字节IPv4地址加2字节自定义数字。

AS（Autonomous System，自治系统）是一组采用统一路由管理策略的网络，AS号用于标识自治系统。这里使用AS号格式组织RD，并不表示冒号后的值是实际客户AS号，也不表示RD直接决定访问权限。

配置RD时填写管理者与自定义编号，类型字段由所选格式确定。需要统一规划RD，保证需要区分的VPN地址空间在传播时不会混淆。

### VPNv4的形成

VPNv4（VPN-IPv4）地址由8字节RD和4字节IPv4地址组成，共12字节，路由还带有前缀长度。原理案例得到两条不同的路由：

| 客户 | 原始IPv4前缀 | RD | VPNv4路由表示 |
| --- | --- | --- | --- |
| 用户X | 192.168.1.0/24 | 100:1 | 100:1:192.168.1.0/24 |
| 用户Y | 192.168.1.0/24 | 200:1 | 200:1:192.168.1.0/24 |

![使用不同RD区分相同IPv4前缀](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-006-p460-vpnv4.png)

PE之间传递的是两条可区分的VPNv4路由，而客户侧仍使用原来的IPv4地址。

RD存在于路由信息中，不是要加进客户业务报文IP头部的字段。业务报文如何保持VPN身份，后面由私网标签解决。

## MP-BGP：在PE之间传递VPN路由

### 为什么需要BGP的多协议扩展

传统BGP-4的IPv4路由信息无法直接表达VPNv4路由，因此PE使用MP-BGP（MultiProtocol BGP，BGP的多协议扩展）交换VPN路由。

BGP使用TCP（Transmission Control Protocol，传输控制协议）提供可靠传输。只要两端PE地址可达，PE就可以跨越中间P设备直接建立BGP会话。P设备需要转发这些控制报文，但不必成为客户VPN路由的BGP对等体。

地址族（Address Family）用来区分BGP处理哪一种路由信息。同一个BGP进程可以维护普通IPv4、VPNv4等不同地址族，但“配置了对等体”与“启用了VPNv4路由交换”是两个步骤。

### MP-BGP怎样携带路由信息

NLRI（Network Layer Reachability Information，网络层可达信息）描述可以到达哪些目的网络。MP-BGP新增两种路径属性：

- `MP_REACH_NLRI`：携带可达路由及下一跳信息。
- `MP_UNREACH_NLRI`：撤销已经不可达的路由。

路径属性是BGP随路由一起发布的信息，用于描述路由并参与处理。VPNv4路由的可达信息还携带MPLS标签，供远端PE后续封装客户报文。

AFI（Address Family Identifier，地址族标识）与SAFI（Subsequent Address Family Identifier，子地址族标识）共同标识路由类型。图中的VPNv4报文使用AFI=1、SAFI=128，表示携带MPLS标签的VPN-IPv4单播路由。

![VPNv4路由的BGP Update抓包字段](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-008-p466-bgp-update.png)

按图中标注检查三类信息：

1. `EXTENDED_COMMUNITIES`中有Route Target，它用于控制路由导入，下一节展开。
2. `MP_REACH_NLRI`中有下一跳`1.1.1.1`，表示到达这个VPN目的前缀，需要把业务运送到该PE。
3. NLRI中有标签`1026`、RD `100:1`和前缀`192.168.1.0`。

图中RT为`1:2`、RD为`100:1`，两者并不相同。这张图是独立的字段展示，参数不能与后面的配置实验混用。

## RT：控制路由进入哪个VPN实例

### Export RT与Import RT

RD让PE2区分两条相同IPv4前缀的VPNv4路由，但PE2还需要决定：哪条导入VPNX，哪条导入VPNY。

RT（Route Target，路由目标），也称VPN Target，是随VPNv4路由传播的BGP扩展团体属性。扩展团体属性是BGP携带附加分类信息的一种属性形式；这里用它表达VPN路由的导出与导入策略。RT长度为8字节，配置形式与RD相似。

每个VPN实例可以配置一个或多个RT，按方向分为：

- Export RT（ERT）：本地VPN路由发布出去时，附加到路由上的RT。
- Import RT（IRT）：本地VPN实例愿意接收哪些RT的路由。

接收PE检查收到路由携带的Export RT。当它与本地某个VPN实例的Import RT匹配时，该路由就可以进入该实例的后续处理。真正的判断条件是“收到的RT与本地Import RT有匹配”，无需两端所有RT值整组相等。

![通过RT将远端路由导入对应VPN实例](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-007-p465-rt.png)

原理案例让X路由携带RT `100:1`，Y路由携带RT `200:1`，PE2分别导入X、Y实例。图中CE3旁的“用户X站点A”为原图标注，按前后拓扑应理解为用户X站点B。

### RD、RT与VRF的关系

| 对象 | 解决的问题 | 对本例的影响 |
| --- | --- | --- |
| VRF | 本地路由与转发隔离 | 两个实例能各自保存192.168.1.0/24 |
| RD | VPN路由前缀的区分 | 100:1与200:1使两个重叠前缀成为不同VPNv4路由 |
| RT | 路由导出、导入策略 | X路由进入X实例，Y路由进入Y实例 |

RD相同不代表两端一定互通，RD不同也不代表两端一定隔离。路由能否被导入，应看RT匹配以及后续路由、隧道条件。

同一条路由可以携带多个RT，一个VPN实例也可以有多个Import RT。这就是通过策略组织Intranet、共享服务等不同互访关系的基础。

RD和RT在传播路由时使用，客户CE最终学习到的仍是普通IPv4路由，客户业务数据也不会因为配置了RD就自动在IP头部增加RD字段。

## 双层标签：分别解决公网运输和私网交付

现在PE2已经知道站点A的路由，并能把普通IPv4路由交给CE3。但CE3发来的报文要穿过骨干网，还存在两个问题：

1. P设备没有客户的`192.168.1.0/24`路由，不能按客户目的地址决定跨骨干网的路径。
2. 到达PE1时，X和Y的客户报文可能使用相同目的地址，PE1需要知道应交给哪一个客户。

MPLS VPN通常使用双层标签，同时携带“送到哪台PE”与“到了PE以后怎样交付”这两类信息。

![公网标签与私网标签的职责](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-009-p469-two-labels.png)

外层标签位于标签栈顶，靠近二层头部；内层标签靠近IP头部。标签栈是有序的多个标签头部，当前MPLS节点首先处理栈顶标签。

### 外层标签与公网LSP

外层标签也称公网标签。本文中它由LDP分发，对应VPN路由下一跳所指向的远端PE地址。P设备根据外层标签把报文沿公网LSP送到远端PE。

例如，从PE2去往PE1的客户流量，不论来自VPNX还是VPNY，都可以使用去往PE1地址的公网LSP。P只需要知道如何到达PE1，无需保存两个客户的全部私网路由。

外层标签在不同链路上可以变化。图中的`6661`与`6662`说明不同跳的标签绑定关系，不是固定的全网隧道编号。

### 内层标签与私网交付

内层标签也称私网标签或VPN标签，由发布VPN路由的PE分配，并通过MP-BGP随VPNv4路由通告给远端PE。

站点A的路由由PE1发布，因此其私网标签由PE1分配。PE2收到这条路由后，在发往站点A的数据报文中使用PE1通告的私网标签。这个标签最终由PE1解释，PE2不能任意替换成一个自己选择的值。

图中私网标签`8888`在跨越P设备时保持不变。它让PE1找到正确的客户转发上下文或下一跳，避免把X的报文交给Y。

### 私网标签的分配粒度

私网标签有两种分配方式：

- 按路由分配：VPN路由表中的每条路由分别获得标签。接收PE可以根据标签关联到具体转发信息，但路由多时标签表项也会增多。
- 按VPN实例分配：一个VPN实例的路由共享一个标签。标签用于识别实例，接收PE再在该实例中查找目的IP，能够节约标签资源。

本例采用按路由分配。不能把“一个私网标签一定只对应一条路由”当作所有设备和配置的固定行为。

## 私网路由交叉与隧道迭代

PE2接收到VPNv4路由，并不表示路由已经具备转发条件。接收端依次进行私网路由交叉和隧道迭代。

私网路由交叉，是收到路由的RT与本地VPN实例Import RT匹配的过程。它决定该路由应进入哪些VPN实例的处理范围。在这一步先进行RT匹配，不先检查隧道，也不先进行最终路由优选。

隧道迭代，是根据VPN路由的下一跳查找可以承载其流量的公网隧道。这里的“迭代”表示一次查找还不能直接得到业务出链路，需要继续解析下一跳：客户前缀指向远端PE，远端PE地址再关联到对应LSP。

![VPN路由下一跳与公网LSP的关联](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-010-p470-route-recursion.png)

PE2收到的路由包含：

- VPNv4前缀：`100:1:192.168.1.0/24`。
- RT：`100:1`，用于匹配本地VPN实例。
- 下一跳：`1.1.1.1`，即PE1的Loopback0地址。
- 私网标签：`8888`，用于到达PE1后的私网交付。

Loopback是逻辑接口，通常用作稳定的设备地址。这里PE1使用`1.1.1.1/32`，`/32`表示一条主机地址路由。PE2需要存在到该地址的公网LSP，图中相应出标签为`6662`。

这就把两张表关联起来：客户路由提供“远端PE地址＋私网标签”，公网LSP提供“到远端PE的出接口和公网标签”。在这里的处理流程中，隧道迭代成功后，路由才具备进入对应VPN实例路由表的条件。

因此，公网IP路由可达、MP-BGP邻居正常、RT匹配、公网LSP存在，分别检查不同环节，不能相互替代。

## MPLS VPN路由交互全过程

![CE到远端CE的完整路由传播过程](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-011-p471-route-process.png)

以用户X站点A的路由传播到站点B为例，完整过程如下：

1. CE1使用IGP或BGP等方式把站点A的IPv4路由交给PE1。
2. PE1在与CE1连接的VPN实例中学习路由，路由进入VPNX。
3. 如果PE与CE使用OSPF等非BGP方式，需要把路由引入BGP的VPN实例地址族；若本身通过BGP学习，则不需要再做同样的路由引入。PE1添加RD构成VPNv4路由，并附加Export RT及私网标签。
4. PE1通过MP-BGP Update消息发布路由，其中携带VPNv4前缀、下一跳、私网标签及RT。
5. PE2匹配Import RT，并关联到PE1的公网LSP，形成VPNX内可用于转发的路由。
6. PE2把相应普通IPv4路由通告给CE3，CE3获得去往站点A的下一跳。

在同一AS内建立的BGP对等体关系称为IBGP（Internal BGP，内部BGP）；不同AS之间建立的关系称为EBGP（External BGP，外部BGP）。后面的实验中，两端PE处于AS 123，使用MP-IBGP；用户Y的CE与PE处于不同AS，使用EBGP。

路由发布方向与业务报文方向要分开看：PE1把站点A的路由发布给PE2，随后访问站点A的报文从PE2走向PE1。私网标签由接收这份业务数据的PE1分配，沿路由传播方向通知PE2，再沿数据转发方向返回PE1。

# MPLS VPN报文转发

下面跟踪用户X从站点B访问站点A的`192.168.1.0/24`。本节图中的I-L表示内层标签，O-L1、O-L2表示不同跳的外层标签，Tunnel-ID表示设备内部用于关联隧道转发信息的标识。

## CE发送普通IP报文

![CE3按照IPv4路由把报文交给PE2](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-012-p474-forward-ce.png)

CE3已经学习到去往`192.168.1.0/24`的路由，按照普通IP转发规则把报文发送给PE2。

CE3没有添加RD、RT或MPLS标签。它只需知道目的网络的下一跳是运营商提供的PE接口。

## 入口PE压入双层标签

![PE2根据入接口查找VPN实例并压入标签](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-013-p475-forward-ingress.png)

对这份从站点B进入骨干网的业务，PE2是入口PE，按以下顺序处理：

1. 根据报文入接口找到VPNX。
2. 在VPNX的转发表中匹配目的地址`192.168.1.0/24`。
3. 根据这条VPN路由的信息压入私网标签I-L，它来自PE1的VPN路由通告。
4. 根据路由下一跳查找到PE1的公网隧道信息。
5. 再压入该公网LSP的外层标签O-L1，把报文发给骨干网下一跳。

入口查表必须先选择VPN实例。若直接使用公网路由表，就失去了客户隔离的上下文；若只有私网标签而没有公网运输路径，P设备也无法仅凭这个私网标签把报文送到PE1。

## P设备处理外层标签

![P设备在骨干网中处理公网标签](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-014-p476-forward-p.png)

P设备读取栈顶外层标签，根据本地标签转发表找到下一跳和标签操作。普通中转节点执行Swap，把O-L1替换成下一跳要求的O-L2。

内层标签I-L与客户IP报文被继续携带，不需要P查找客户目的网段。这正是骨干网能够服务大量VPN而不保存各客户路由的原因。

图中只有一个P，重点是说明中间节点处理外层标签。实际最后一跳是否执行交换或弹出，取决于PHP等标签行为，后面单独解释。

## 出口PE处理私网标签

![PE1处理标签后将普通IPv4报文交给CE1](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-015-p477-forward-egress.png)

按本原理图的“两层标签到达出口”流程，PE1先移除公网标签，再处理私网标签。

本例采用按路由分配私网标签，PE1根据内层标签确定相应下一跳，移除私网标签后，把普通IPv4报文发给用户X的CE1。若使用按VPN实例分配标签的方式，则先由标签识别VPN实例，再在该实例内查目的IP。

PE1不会因为X与Y拥有相同网段就随意选择其中一个CE。私网标签提供了客户转发上下文，使报文回到正确的“查表房间”。

## 远端CE完成IP转发

![CE1接收IPv4报文并继续向站点内部转发](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-016-p478-forward-destination.png)

CE1收到不带MPLS标签的IPv4报文，再按自己的普通IP路由表转发到站点A的目的设备。

业务报文在CE侧保持普通IPv4形式，在骨干网内部通过标签运输。返回流量要重新按反方向的路由和LSP进行转发，正向路由存在不能证明反向路径一定完整。

## PHP对标签栈的影响

PHP（Penultimate Hop Popping，次末跳弹出）让倒数第二跳提前弹出最外层标签。出口为相应FEC通告隐式空标签3，倒数第二跳发现出标签为3，就执行Pop，直接把剩余内容交给出口。

本例使用的LDP配置默认通告隐式空标签。因此，配置实验中最后一个P可能先弹出公网标签，PE收到的是“私网标签＋IP报文”，而不是两层标签。

| 所在链路 | 未在前一跳弹出公网标签时 | 对公网标签执行PHP时 |
| --- | --- | --- |
| 入口PE到第一个P | 公网标签＋私网标签＋IP | 公网标签＋私网标签＋IP |
| 最后一个P到出口PE | 公网标签＋私网标签＋IP | 私网标签＋IP |
| 出口PE到CE | 普通IPv4报文 | 普通IPv4报文 |

隐式空标签3是控制平面通告的弹出指令，不作为普通标签压入该链路上的数据报文。对双层标签报文进行PHP时，弹出的是栈顶公网标签，私网标签仍由出口PE处理。

结合PHP来看，外层标签可以在P或PE弹出，内层标签负责出口私网交付的分工不变。不能仅凭某条链路只看到一层标签，就判断VPN封装失败。

# MPLS VPN配置与实现

## 配置案例与数据规划

### 实验拓扑

![MPLS VPN配置实验的接口地址与AS规划](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-017-p484-lab-topology.png)

原理部分主要用同一目的前缀解释地址重叠，配置实验进一步明确了两端站点：左端使用`192.168.1.0/24`，右端使用`192.168.2.0/24`；X与Y仍可以重复使用这些地址。

| 设备或链路 | 地址与协议规划 |
| --- | --- |
| PE1、P、PE2 | 属于AS 123 |
| PE1 Loopback0 | 1.1.1.1/32 |
| P Loopback0 | 2.2.2.2/32 |
| PE2 Loopback0 | 3.3.3.3/32 |
| PE1 GE0/0/0—P GE0/0/0 | 10.0.12.1/24—10.0.12.2/24 |
| P GE0/0/1—PE2 GE0/0/0 | 10.0.23.2/24—10.0.23.3/24 |
| CE1、CE2接入PE1 | CE侧192.168.100.1/24，PE侧192.168.100.2/24，分属不同VPN实例 |
| CE3、CE4接入PE2 | CE侧192.168.200.1/24，PE侧192.168.200.2/24，分属不同VPN实例 |
| VPNX客户接入协议 | CE1—PE1、CE3—PE2运行OSPF |
| VPNY客户接入协议 | CE2处于AS 100，CE4处于AS 200，与PE运行EBGP |

同一PE上的两个客户接口可以配置相同地址，是因为它们分别属于VPNX和VPNY。若尚未绑定VPN实例，不能把这些地址当作普通公网接口地址直接部署。

### VPN参数规划

![RD、Import RT、Export RT及接口规划](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-018-p486-lab-plan.png)

各实例的参数如下：

| PE | VPN实例 | RD | Import RT | Export RT | 客户接口 |
| --- | --- | --- | --- | --- | --- |
| PE1 | VPNX | 100:1 | 100:321 | 100:123 | GE0/0/1 |
| PE2 | VPNX | 100:1 | 100:123 | 100:321 | GE0/0/1 |
| PE1 | VPNY | 200:1 | 200:234 | 200:432 | GE0/0/2 |
| PE2 | VPNY | 200:1 | 200:432 | 200:234 | GE0/0/2 |

从PE1向PE2发送X路由，携带`100:123`，与PE2 VPNX的Import RT匹配；反向发送携带`100:321`，与PE1 VPNX的Import RT匹配。两个方向各自完成匹配，才能交换双向路由。

RD需要保证应当区分的VPNv4路由不会混淆。本实验中，同一VPN在两端PE使用相同RD，但左右站点前缀不同，因此生成的VPNv4前缀仍然不同；VPNX与VPNY使用不同RD区分重叠地址。这个例子不代表所有部署都应在两端复用RD。

### 配置顺序与命令范围

先完成骨干网IGP、MPLS/LDP、MP-BGP，再配置VPN实例、接口绑定和PE—CE路由交换。这样先建立到远端PE的运输条件，再接入客户路由。

配置前应完成图中接口与Loopback地址配置，并确保接口可用。以下按拓扑中的设备角色逐步配置。

## 骨干网IGP配置

骨干网采用单区域OSPF（Open Shortest Path First，开放最短路径优先）。OSPF通过邻居交换链路状态信息，在区域内计算到各网段的路由。这里它只负责PE、P的公网路由，不承载客户私网路由。

PE1配置如下：

```text
[PE1]ospf 100 router-id 1.1.1.1
[PE1-ospf-100]area 0
[PE1-ospf-100-area-0.0.0.0]network 10.0.12.1 0.0.0.0
[PE1-ospf-100-area-0.0.0.0]network 1.1.1.1 0.0.0.0
```

`ospf 100`创建或进入本地OSPF进程100。进程号用于设备本地管理，`router-id 1.1.1.1`则标识该OSPF路由器。`area 0`进入骨干区域。

`network`在指定区域中选择运行OSPF的接口。`0.0.0.0`是精确匹配的反掩码，这里分别匹配骨干互联接口地址和Loopback地址，并不是把这两个地址配置成新的接口IP。

P也需要把两侧骨干接口及Loopback0加入该区域，PE2需要把连接P的接口及Loopback0加入该区域。最终公网路由必须能到达两端PE的`/32`地址，否则MP-BGP会话和隧道迭代都缺少基础。

P与PE2的对应配置如下，骨干OSPF统一使用进程100、区域0：

```text
[P]ospf 100 router-id 2.2.2.2
[P-ospf-100]area 0
[P-ospf-100-area-0.0.0.0]network 10.0.12.2 0.0.0.0
[P-ospf-100-area-0.0.0.0]network 10.0.23.2 0.0.0.0
[P-ospf-100-area-0.0.0.0]network 2.2.2.2 0.0.0.0
```

```text
[PE2]ospf 100 router-id 3.3.3.3
[PE2-ospf-100]area 0
[PE2-ospf-100-area-0.0.0.0]network 10.0.23.3 0.0.0.0
[PE2-ospf-100-area-0.0.0.0]network 3.3.3.3 0.0.0.0
```

## 骨干网MPLS与LDP配置

IP连通以后，仍要为骨干接口启用MPLS与LDP，建立PE间的公网LSP。PE1配置如下：

```text
[PE1]mpls lsr-id 1.1.1.1
[PE1]mpls
[PE1-mpls]mpls ldp
[PE1-mpls-ldp]interface GigabitEthernet 0/0/0
[PE1-GigabitEthernet0/0/0]mpls
[PE1-GigabitEthernet0/0/0]mpls ldp
```

LSR（Label Switching Router，标签交换路由器）是具备MPLS转发能力的设备。`mpls lsr-id`为本设备配置唯一的LSR标识，本例使用Loopback地址。

全局`mpls`使能MPLS功能，全局`mpls ldp`使能LDP。接口下的同名命令再让该骨干链路具备MPLS与LDP能力。只启用全局功能而遗漏接口配置，无法在该链路建立所需标签转发关系。

P与PE2也按拓扑启用全局功能：P使用LSR ID `2.2.2.2`，PE2使用`3.3.3.3`；P的两个骨干接口和PE2的GE0/0/0均需启用MPLS/LDP。客户接入接口按本实验使用普通IP路由，无需为了接入VPN而添加MPLS标签功能。

P与PE2配置如下，命令块从系统视图开始：

```text
[P]mpls lsr-id 2.2.2.2
[P]mpls
[P-mpls]mpls ldp
[P-mpls-ldp]interface GigabitEthernet 0/0/0
[P-GigabitEthernet0/0/0]mpls
[P-GigabitEthernet0/0/0]mpls ldp
[P-GigabitEthernet0/0/0]interface GigabitEthernet 0/0/1
[P-GigabitEthernet0/0/1]mpls
[P-GigabitEthernet0/0/1]mpls ldp
```

```text
[PE2]mpls lsr-id 3.3.3.3
[PE2]mpls
[PE2-mpls]mpls ldp
[PE2-mpls-ldp]interface GigabitEthernet 0/0/0
[PE2-GigabitEthernet0/0/0]mpls
[PE2-GigabitEthernet0/0/0]mpls ldp
```

![PE1的OSPF与MPLS LDP配置](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-019-p487-config-igp-ldp.png)

上半部分提供骨干IP可达性，下半部分建立标签运输能力，两者是先后依赖的关系。

## PE之间的MP-BGP配置

通过Loopback0在两端PE建立MP-IBGP，PE1配置如下：

```text
[PE1]bgp 123
[PE1-bgp]router-id 1.1.1.1
[PE1-bgp]peer 3.3.3.3 as-number 123
[PE1-bgp]peer 3.3.3.3 connect-interface LoopBack 0
[PE1-bgp]ipv4-family vpnv4 unicast
[PE1-bgp-af-vpnv4]peer 3.3.3.3 enable
```

`bgp 123`进入AS 123的BGP进程；对端也处于AS 123，所以这是IBGP关系。`peer 3.3.3.3 as-number 123`定义远端PE2对等体，`connect-interface LoopBack 0`指定以本地Loopback0作为会话源接口。

本例中，PE间使用`/32`的Loopback地址建立MP-IBGP，以便下一跳能够关联到相应公网LSP。它既是BGP会话端点，又是客户路由流量的公网运输目的。

`ipv4-family vpnv4 unicast`进入VPNv4单播地址族，`peer ... enable`在这个地址族中启用对等体。仅配置BGP对等体的AS号，并不能代替VPNv4地址族使能。

PE2按同一关系配置：本地AS为123，Router ID为`3.3.3.3`，对等体为`1.1.1.1`，使用本地Loopback0，并在VPNv4地址族中使能该对等体。

PE2配置如下：

```text
[PE2]bgp 123
[PE2-bgp]router-id 3.3.3.3
[PE2-bgp]peer 1.1.1.1 as-number 123
[PE2-bgp]peer 1.1.1.1 connect-interface LoopBack 0
[PE2-bgp]ipv4-family vpnv4 unicast
[PE2-bgp-af-vpnv4]peer 1.1.1.1 enable
```

![PE1的VPNv4对等体配置](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-020-p488-config-mp-bgp.png)

VPNv4路由过滤命令如下：

```text
[PE-bgp-af-vpnv4]policy vpn-target
```

它根据VPN-Target过滤接收的VPN路由，缺省已经启用。本基本实验按缺省使用；是否需要关闭过滤属于特定组网的配置判断，不能把关闭过滤作为VPN不通时的通用处理。

## 骨干网配置验证

先检查公网LSP，再检查VPNv4邻居：

```text
[PE1]display mpls lsp
[PE2]display mpls lsp
[PE1]display bgp vpnv4 all peer
```

![公网LSP和MP-BGP邻居状态](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-021-p489-verify-backbone.png)

PE1到`3.3.3.3/32`的LSP出标签为`1025`，PE2到`1.1.1.1/32`的LSP出标签为`1024`。表中FEC表示运输目的，In/Out Label表示入标签与出标签，In/Out IF表示入接口与出接口；`NULL`表示该位置没有相应标签。

本地PE地址对应的`3/NULL`与隐式空标签行为有关，不能理解为链路上会发送标签3。

BGP输出中的`Established`表示会话建立成功。此时图中的`PrefRcv`为0，表示尚未接收VPN路由前缀；在客户接入尚未完成的阶段，这是合理状态。邻居建立成功只能证明控制会话正常，不能证明客户路由和业务已经就绪。

## VPN实例配置

### VPN实例基本命令

VPN实例的配置顺序是：创建VPN实例，使能IPv4地址族，配置RD和RT。

```text
[PE]ip vpn-instance vpn-instance-name
[PE-vpn-instance-InstanceName]ipv4-family
[PE-vpn-instance-InstanceName-af-ipv4]route-distinguisher route-distinguisher
[PE-vpn-instance-InstanceName-af-ipv4]vpn-target vpn-target both
```

上面的实例名与RD、RT参数是语法占位符，需要替换成数据规划中的值。`ip vpn-instance`创建独立路由环境，`ipv4-family`进入该实例的IPv4地址族，`route-distinguisher`使其路由能够转换成VPNv4形式。

`vpn-target`的方向参数含义如下：

| 参数 | 用途 |
| --- | --- |
| import-extcommunity | 配置本实例的Import RT |
| export-extcommunity | 配置本实例的Export RT |
| both | 同时把该值配置为Import RT和Export RT |

一条命令最多配置8个VPN-Target，需要更多值时可以多次执行。实验使用不同的导入、导出值，因此分别配置方向。

在本例采用的设备配置形式中，地址族的RD一旦配置后不能直接修改或删除；变更需去使能相应地址族或删除实例后重新配置。这会涉及已有VPN业务，因此应先完成规划。

### PE1的VPNX与VPNY配置

PE1的实例配置如下：

```text
[PE1]ip vpn-instance VPNX
[PE1-vpn-instance-VPNX]route-distinguisher 100:1
[PE1-vpn-instance-VPNX-af-ipv4]vpn-target 100:321 import-extcommunity
[PE1-vpn-instance-VPNX-af-ipv4]vpn-target 100:123 export-extcommunity
[PE1-vpn-instance-VPNX-af-ipv4]quit
[PE1-vpn-instance-VPNX]quit
[PE1]ip vpn-instance VPNY
[PE1-vpn-instance-VPNY]route-distinguisher 200:1
[PE1-vpn-instance-VPNY-af-ipv4]vpn-target 200:234 import-extcommunity
[PE1-vpn-instance-VPNY-af-ipv4]vpn-target 200:432 export-extcommunity
[PE1-vpn-instance-VPNY-af-ipv4]quit
[PE1-vpn-instance-VPNY]quit
```

![PE1的VPN实例配置](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-022-p490-config-vrf.png)

图中在实例视图执行RD命令后，提示符进入IPv4地址族。支持独立地址族视图的设备可以先执行`ipv4-family`，再配置RD和RT。操作时应辨认当前视图，提示符用于显示所在视图，无需作为命令输入。

PE2也创建VPNX与VPNY，按数据规划使用对应的RD，并把每个VPN的Import RT、Export RT配置为对向匹配的值。实例名称相同便于管理，实际路由导入仍由RT决定。

PE2按数据规划配置如下：

```text
[PE2]ip vpn-instance VPNX
[PE2-vpn-instance-VPNX]route-distinguisher 100:1
[PE2-vpn-instance-VPNX-af-ipv4]vpn-target 100:123 import-extcommunity
[PE2-vpn-instance-VPNX-af-ipv4]vpn-target 100:321 export-extcommunity
[PE2-vpn-instance-VPNX-af-ipv4]quit
[PE2-vpn-instance-VPNX]quit
[PE2]ip vpn-instance VPNY
[PE2-vpn-instance-VPNY]route-distinguisher 200:1
[PE2-vpn-instance-VPNY-af-ipv4]vpn-target 200:432 import-extcommunity
[PE2-vpn-instance-VPNY-af-ipv4]vpn-target 200:234 export-extcommunity
[PE2-vpn-instance-VPNY-af-ipv4]quit
[PE2-vpn-instance-VPNY]quit
```

## 接口绑定VPN实例

创建VPN实例后，还要告诉PE哪些接入接口属于这个实例。PE1配置如下：

```text
[PE1]interface GigabitEthernet 0/0/1
[PE1-GigabitEthernet0/0/1]ip binding vpn-instance VPNX
[PE1-GigabitEthernet0/0/1]ip address 192.168.100.2 24
[PE1-GigabitEthernet0/0/1]interface GigabitEthernet 0/0/2
[PE1-GigabitEthernet0/0/2]ip binding vpn-instance VPNY
[PE1-GigabitEthernet0/0/2]ip address 192.168.100.2 24
```

![接口绑定VPN实例及地址配置](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-023-p491-config-binding.png)

`ip binding vpn-instance`改变接口所属的路由环境。绑定或取消绑定会清除接口的IP地址、三层特性与IP相关路由协议配置，因此顺序是先绑定，再配置地址及相关路由功能。

两个接口都使用`192.168.100.2/24`，但分别位于VPNX、VPNY。通过不同入接口收到的报文，分别进入对应VPN实例查表。

PE2的GE0/0/1绑定VPNX，GE0/0/2绑定VPNY；两者按拓扑使用`192.168.200.2/24`。骨干接口GE0/0/0保留在公网路由环境中，供OSPF、LDP和PE间运输使用。

PE2的接入配置如下：

```text
[PE2]interface GigabitEthernet 0/0/1
[PE2-GigabitEthernet0/0/1]ip binding vpn-instance VPNX
[PE2-GigabitEthernet0/0/1]ip address 192.168.200.2 24
[PE2-GigabitEthernet0/0/1]interface GigabitEthernet 0/0/2
[PE2-GigabitEthernet0/0/2]ip binding vpn-instance VPNY
[PE2-GigabitEthernet0/0/2]ip address 192.168.200.2 24
```

## VPNX通过OSPF交换路由

### 创建VPN实例内的OSPF进程

VPNX使用OSPF连接客户。PE1需要创建与VPNX绑定的OSPF进程，不能把客户路由加入骨干网的OSPF进程100。

配置如下：

```text
[PE1]ospf 2 vpn-instance VPNX
[PE1-ospf-2]area 0
[PE1-ospf-2-area-0.0.0.0]network 192.168.100.0 0.0.0.255
[PE1-ospf-2-area-0.0.0.0]quit
```

`vpn-instance VPNX`把OSPF进程2放入VPNX路由环境。`network 192.168.100.0 0.0.0.255`选择该网段内的接口运行OSPF，建立CE1—PE1邻居关系。

CE1按照普通OSPF方式运行，发布站点A的`192.168.1.0/24`；CE3发布站点B的`192.168.2.0/24`。PE2在VPNX内运行客户OSPF，接入网段为`192.168.200.0/24`。这些设置对应原拓扑，客户OSPF与公网OSPF各自在自己的路由环境中工作。

CE侧需要在普通OSPF进程的区域0中选择客户接入接口及站点接口。CE侧OSPF进程号可按设备本地规划选择；相应的接口匹配命令由拓扑网段确定：

| CE | 区域0内的network命令 | 作用 |
| --- | --- | --- |
| CE1 | `network 192.168.100.0 0.0.0.255` | 与PE1建立客户侧OSPF邻居 |
| CE1 | `network 192.168.1.0 0.0.0.255` | 发布左侧站点网段 |
| CE3 | `network 192.168.200.0 0.0.0.255` | 与PE2建立客户侧OSPF邻居 |
| CE3 | `network 192.168.2.0 0.0.0.255` | 发布右侧站点网段 |

### 在客户OSPF与BGP之间双向引入路由

路由引入，是把一种路由协议已经学习到的路由交给另一种路由协议发布。VPNX左侧由OSPF学习客户路由，跨骨干网需要MP-BGP，右侧又需要通过OSPF通知CE，因此两个方向都要配置。

```text
[PE1]ospf 2 vpn-instance VPNX
[PE1-ospf-2]import-route bgp
[PE1-ospf-2]quit
[PE1]bgp 123
[PE1-bgp]ipv4-family vpn-instance VPNX
[PE1-bgp-VPNX]import-route ospf 2
```

`ipv4-family vpn-instance VPNX`进入BGP的VPNX IPv4地址族，与`ipv4-family vpnv4`的职责不同：前者处理某个客户实例内的IPv4路由，后者负责PE间VPNv4路由交换。

`import-route ospf 2`把VPNX客户OSPF路由引入该实例的BGP；OSPF视图中的`import-route bgp`把远端VPN路由交给客户OSPF。少了前者，本地站点路由无法进入跨PE传播；少了后者，远端路由可能已经到达PE，却没有继续通知客户CE。

PE2也需要实现客户OSPF与BGP的路由双向引入。`import-route bgp`的通用语法包含可选参数`permit-ibgp`，本例在VPN实例的OSPF进程中使用`import-route bgp`。VPN场景的路由引入应结合实例内的协议行为配置。

PE2配置如下：

```text
[PE2]ospf 2 vpn-instance VPNX
[PE2-ospf-2]area 0
[PE2-ospf-2-area-0.0.0.0]network 192.168.200.0 0.0.0.255
[PE2-ospf-2-area-0.0.0.0]quit
[PE2-ospf-2]import-route bgp
[PE2-ospf-2]quit
[PE2]bgp 123
[PE2-bgp]ipv4-family vpn-instance VPNX
[PE2-bgp-VPNX]import-route ospf 2
```

## VPNY通过EBGP交换路由

用户Y的CE2属于AS 100，CE4属于AS 200，运营商PE属于AS 123。两端客户分别与PE建立EBGP关系。

CE2配置如下：

```text
[CE2]bgp 100
[CE2-bgp]peer 192.168.100.2 as-number 123
[CE2-bgp]network 192.168.1.0 24
[CE2-bgp]quit
```

`peer`指定对端PE的接入地址与AS号。`network 192.168.1.0 24`把本地路由表中存在的该精确前缀引入BGP发布。它不会创建接口地址，也不会凭空生成一条不存在的路由；本例以前缀对应的站点网络已经存在为前提。

PE1在VPNY的BGP实例地址族配置客户对等体：

```text
[PE1]bgp 123
[PE1-bgp]ipv4-family vpn-instance VPNY
[PE1-bgp-VPNY]peer 192.168.100.1 as-number 100
```

![客户OSPF双向引入与客户EBGP配置](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-024-p492-config-routing.png)

左半图是VPNX的OSPF接入，右半图是VPNY的EBGP接入。

PE2在VPNY地址族配置CE4为对等体，对端地址为`192.168.200.1`、AS号为200；CE4以AS 200连接PE2的`192.168.200.2`、AS 123，并发布本地`192.168.2.0/24`。

右侧CE4与PE2配置如下：

```text
[CE4]bgp 200
[CE4-bgp]peer 192.168.200.2 as-number 123
[CE4-bgp]network 192.168.2.0 24
[CE4-bgp]quit
[PE2]bgp 123
[PE2-bgp]ipv4-family vpn-instance VPNY
[PE2-bgp-VPNY]peer 192.168.200.1 as-number 200
```

与VPNX不同，VPNY的客户路由本来就是通过BGP进入实例地址族，无需再做OSPF到BGP的路由引入。CE侧配置保持普通EBGP形式，VRF、RD、RT以及跨骨干标签运输由PE处理。

# MPLS VPN配置验证

## 检查CE的路由学习情况

客户侧路由表可以验证“远端站点路由是否已经完成从CE到CE的传播”。查看命令如下：

```text
[CE1]display ip routing-table
[CE3]display ip routing-table
[CE2]display ip routing-table
[CE4]display ip routing-table
```

### VPNX的验证结果

![VPNX两端CE的路由表](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-025-p493-verify-vpnx.png)

重点关注：

- CE1学习到远端`192.168.2.0/24`，协议为OSPF，下一跳为`192.168.100.2`。
- CE3学习到远端`192.168.1.0/24`，协议为OSPF，下一跳为`192.168.200.2`。

两端都把运营商PE当作普通IP下一跳。CE不需要出现VPNv4地址，也不需要知道私网标签。

图中还出现`O_ASE`，表示OSPF自治系统外部路由。不能认为“BGP引入OSPF后，所有路由一定都成为外部路由”：MPLS VPN中的OSPF/BGP互操作还会携带原OSPF路由信息，并依据这些信息恢复适当的路由类型。

在OSPF与BGP的互操作中，域标识Domain ID用于判断是否处于同一OSPF路由域，Route Type用于携带原OSPF路由类型。当域标识匹配且原路由为内部或区域间类型时，可以生成Type-3 LSA；LSA（Link State Advertisement，链路状态通告）是OSPF描述拓扑或路由信息的消息，Type-3用于描述区域间网络。因而本图远端站点网段显示OSPF，而部分接入网段显示O_ASE，并不矛盾。

### VPNY的验证结果

![VPNY两端CE的路由表](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-026-p494-verify-vpny.png)

CE2收到`192.168.2.0/24`的EBGP路由，下一跳为PE1的`192.168.100.2`，说明用户Y的远端站点路由已经返回客户侧。

**原图CE4输出有地址标注不一致。** 配置拓扑中，CE4—PE2链路为`192.168.200.0/24`，但本图CE4输出使用了`192.168.100.x`地址，直连`192.168.2.0/24`的下一跳也写成`192.168.1.254`。这些字段不能作为CE4地址配置依据；本实验右侧接入关系应以拓扑为准。

验证时应确认CE4确实学习到左侧`192.168.1.0/24`，其EBGP下一跳对应右侧PE2接入地址。协议类型证明路由通过哪个客户协议送达，下一跳证明该路由从客户侧应交给谁。

## 检查VPN路由与双层标签

客户路由表说明路由已经传播到CE，PE的详细路由与LSP则说明其流量如何穿越骨干网。使用以下命令检查PE2到VPNX站点A的转发依据：

```text
[PE2]display bgp vpnv4 vpn-instance VPNX routing-table 192.168.1.0 24
[PE2]display mpls lsp
```

![PE2的VPN路由、公网LSP和双层标签抓包](https://raw.githubusercontent.com/wiki/songyang8964/ThoughtLog/assets/datacom-hcip-19/image-027-p495-verify-labels-capture.png)

左侧VPN路由输出中：

- `From: 1.1.1.1`：该路由来自PE1。
- `Original nexthop: 1.1.1.1`：业务流量需要运送到PE1。
- `Label information (Received/Applied): 1026/NULL`：接收到的私网标签为1026。

右侧公网LSP中，FEC `1.1.1.1/32`的入口出标签为1024。这样，客户路由下一跳与公网LSP目的地址一致，能关联出标签运输路径。

下面的抓包显示，从`192.168.2.254`到`192.168.1.254`的ICMP请求包含两层MPLS头部：外层标签1024，内层标签1026。ICMP（Internet Control Message Protocol，互联网控制消息协议）在这里承载ping请求，用于检验IP通信。

MPLS头部的S位是Bottom of Stack（栈底位）。外层S=0表示后面还有标签，内层S=1表示它是最后一层标签。因此抓包中的1024、1026分别对应公网运输和私网交付，并不是两条互不相关的LSP。

图中还显示EXP与TTL：EXP是服务等级相关字段，TTL（Time To Live，生存时间）限制报文可经过的跳数，防止环路中的无限转发。这两个字段不承担本实验的VPN路由区分功能。

标签值由协议动态分配，实际设备不必得到与截图相同的数字。验证重点是“VPN路由收到的私网标签”和“到该路由下一跳的公网LSP出标签”能与抓包对应。若捕获的是PHP之后的链路，则只能看到私网标签，这是前述标签弹出行为的结果。

这张图显示了请求报文的双层标签封装。验证双向通信还需要检查回复报文、反向路由及相应链路状态；客户间隔离则需要结合VPN实例与出口接口检查。

## 按路由传播顺序定位问题

基本MPLS VPN问题可以沿同一条路由链定位，而不是反复修改RD、RT和BGP参数：

| 检查位置 | 要确认的事实 | 该环节失败时应检查的配置 |
| --- | --- | --- |
| 本地CE | 本地站点前缀存在，且已经向PE发布 | 客户接口与站点路由、OSPF发布或BGP network |
| 本地PE客户侧 | 路由进入正确VPN实例 | 接口绑定、客户OSPF进程所属实例、VPN实例内BGP对等体 |
| 本地PE到远端PE | 客户路由进入跨PE的VPNv4传播 | OSPF到BGP引入、VPNv4地址族对等体使能 |
| 远端PE路由导入 | 收到的Export RT匹配目标实例Import RT | 两端RT方向、实例参数 |
| 远端PE转发条件 | 到发布PE下一跳的公网LSP可用 | 骨干IGP、PE /32路由、全局与接口MPLS/LDP |
| 远端CE | 学习到对应的普通IPv4路由 | BGP到客户OSPF引入、客户BGP对等体及发布关系 |
| 数据与回复 | 正向和反向都能按各自路由转发 | 双向路由、标签路径及出口客户链路 |

例如，VPNv4邻居已经Established而CE没有远端路由，就应继续检查客户路由发布、路由引入和RT匹配；VPN路由已经收到却不能形成转发路径，则需要核对其下一跳能否迭代到公网LSP。

隔离检查应结合VRF中的路由与接口归属进行。由于X和Y的地址重叠，只看一次ping成功无法识别到达的是哪个客户网络；需要明确报文来自哪个客户接口、进入哪个实例，以及出口实际交给哪个CE。
