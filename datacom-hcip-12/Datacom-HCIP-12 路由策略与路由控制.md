# Datacom-HCIP-12 路由策略与路由控制

目录

- [路由控制概述](#路由控制概述)
  - [技术背景](#技术背景)
  - [路由控制概述](#路由控制概述-1)
  - [路由匹配工具](#路由匹配工具)
    - [匹配工具1：访问控制列表](#匹配工具1访问控制列表)
      - [通配符](#通配符)
      - [ACL的分类与基本ACL](#acl的分类与基本acl)
      - [ACL的匹配机制](#acl的匹配机制)
      - [ACL的匹配顺序及匹配结果](#acl的匹配顺序及匹配结果)
      - [配置顺序（config模式）](#配置顺序config模式)
      - [常用匹配举例](#常用匹配举例)
    - [匹配工具2：IP前缀列表](#匹配工具2ip前缀列表)
      - [IP-Prefix的匹配机制](#ip-prefix的匹配机制)
      - [IP-Prefix的匹配示例](#ip-prefix的匹配示例)
      - [IP-Prefix的基础配置命令](#ip-prefix的基础配置命令)
      - [IP-Prefix的配置举例](#ip-prefix的配置举例)
  - [路由策略工具](#路由策略工具)
    - [策略工具1：Filter-Policy](#策略工具1filter-policy)
      - [Filter-Policy在距离矢量路由协议中的应用](#filter-policy在距离矢量路由协议中的应用)
      - [Filter-Policy的基础配置命令](#filter-policy的基础配置命令)
      - [OSPF中使用Filter-Policy](#ospf中使用filter-policy)
      - [IS-IS中使用Filter-Policy](#is-is中使用filter-policy)
      - [BGP中使用Filter-Policy](#bgp中使用filter-policy)
    - [策略工具2：Route-Policy](#策略工具2route-policy)
      - [Route-Policy的组成](#route-policy的组成)
      - [Route-Policy的匹配顺序](#route-policy的匹配顺序)
      - [Route-Policy的基础配置命令](#route-policy的基础配置命令)
- [路由控制案例](#路由控制案例)
  - [对接收的路由进行过滤](#对接收的路由进行过滤)
  - [对发布的路由进行过滤](#对发布的路由进行过滤)
  - [修改路由属性](#修改路由属性)
  - [双点双向路由重发布](#双点双向路由重发布)
    - [次优路径问题](#次优路径问题)
    - [解决次优路径问题](#解决次优路径问题)
    - [路由环路问题](#路由环路问题)
    - [解决路由环路问题](#解决路由环路问题)

  
在复杂的数据通信网络中，根据实际组网需求，往往需要实施一些路由策略对路由信息进行过滤、属性设置等操作，通过对路由的控制，可以影响数据流量转发。  
路由策略并非单一的技术或者协议，而是一个技术专题或方法论，里面包含了多种工具及方法。  
本文主要介绍网络中常用的路由选择工具以及路由策略的原理与配置。

# 路由控制概述

## 技术背景

![](assets/datacom-hcip-12/image-001-d50ff28bf1.png)

R1上将业务A、B、C的网段路由引入时希望不引入业务C网段路由，同时R3上将OSPF路由引入到IS-IS中时，同样只希望引入B业务网段路由。  
此时需要一个工具在引入路由时进行限制。

## 路由控制概述

路由控制可以通过路由策略（Route-Policy）实现，路由策略应用灵活而广泛，有以下几种常见方式：  
控制路由的发布：通过路由策略对发布的路由进行过滤，只发布满足条件的路由。  
控制路由的接收：通过路由策略对接收的路由进行过滤，只接收满足条件的路由。  
控制路由的引入：通过路由策略控制从其他路由协议引入的路由条目，只有满足条件的路由才会被引入。

![](assets/datacom-hcip-12/image-002-7e11a859c7.png)

## 路由匹配工具

### 匹配工具1：访问控制列表

访问控制列表（Access Control List，ACL）是一个匹配工具，能够对报文及路由进行匹配和区分。  
ACL由若干条permit或deny语句组成。每条语句就是该ACL的一条规则，每条语句中的permit或deny就是与这条规则相对应的处理动作。

![](assets/datacom-hcip-12/image-003-dd0be17e36.png)

#### 通配符

![](assets/datacom-hcip-12/image-004-f6d4a26794.png)

#### ACL的分类与基本ACL

![](assets/datacom-hcip-12/image-005-ef26708e95.png)

#### ACL的匹配机制

![](assets/datacom-hcip-12/image-006-db7864b444.png)

#### ACL的匹配顺序及匹配结果

#### 配置顺序（config模式）

系统按照ACL规则编号从小到大的顺序进行报文匹配，规则编号越小越容易被匹配。

![](assets/datacom-hcip-12/image-007-09db749476.png)

#### 常用匹配举例

![](assets/datacom-hcip-12/image-008-e381b31ad7.png)

**基本ACL的基础配置命令**

1.创建基本ACL  
`[Huawei] acl [ number ] acl-number [ match-order config ]`  
使用编号(2000~2999)创建一个数字型的基本ACL,并进入基本ACL视图。  
`[Huawei] acl name acl-name { basic | acl-number } [ match-order config ]`  
使用名称创建一个命名型的基本ACL,并进入基本ACL视图。  
2. 配置基本ACL的规则  
`[Huawei-acl-basic-2000] rule [ rule-id ] { deny | permit } [ source { source-address source-wildcard | any } | time-range time-name ]`  
在基本ACL视图下,通过此命令来配置基本ACL的规则。

### 匹配工具2：IP前缀列表

IP前缀列表（IP-Prefix List）是将路由条目的网络地址、掩码长度作为匹配条件的过滤器，可在各路由协议发布和接收路由时使用。  
不同于ACL，IP-Prefix List能够同时匹配IP地址前缀长度以及掩码长度，增强了匹配的精确度。

![](assets/datacom-hcip-12/image-009-fcba1bcb45.png)

#### IP-Prefix的匹配机制

![](assets/datacom-hcip-12/image-010-db57cf6083.png)

#### IP-Prefix的匹配示例

![](assets/datacom-hcip-12/image-011-aa9dc06697.png)

#### IP-Prefix的基础配置命令

1. 创建IPv4地址前缀列表

```
[Huawei] ip ip-prefix ip-prefix-name [ index index-number ] { permit | deny } ipv4-address mask-length [ match-
network ] [ greater-equal greater-equal-value ] [ less-equal less-equal-value ]
```

创建IPv4地址前缀列表或增加其中一个表项。  
ip-prefix-name:指定地址前缀列表的名称。  
index index-number:指定本匹配项在地址前缀列表中的序号。  
permit:指定地址前缀列表的匹配模式为允许。  
deny:指定地址前缀列表的匹配模式为拒绝。  
ipv4-address mask-length:指定IP地址和指定掩码长度。  
greater-equal greater-equal-value:指定掩码长度匹配范围的下限。  
less-equal less-equal-value:指定掩码长度匹配范围的上限。

#### IP-Prefix的配置举例

![](assets/datacom-hcip-12/image-012-760aeeb652.png)

单语句匹配  
`ip ip-prefix aa index 10 permit 10.1.1.0 24`  
Case1:路由10.1.1.0/24被Permit,其他都被Deny。  
`ip ip-prefix bb index 10 deny 10.1.1.0 24`  
□ Case2:路由全部被Deny。

多语句匹配  
`ip ip-prefix aa index 10 deny 10.1.1.0 24`  
`ip ip-prefix aa index 20 permit 10.1.1.1 32`  
Case1:路由10.1.1.0/24被Deny,路由10.1.1.1/32被Permit,其他路由都被Deny。  
`ip ip-prefix bb index 10 permit 10.1.1.0 24 greater-equal 26 less-equal 32`  
Case2:路由10.1.1.0/26,10.1.1.1/32被Permit,其他路由被Deny。

通配地址匹配  
`ip ip-prefix aa index 10 permit 10.0.0.0 8 less-equal 32`  
Case1:所有掩码长度在8到32的路由都被Permit。  
`ip ip-prefix bb index 10 deny 10.1.1.0 24 less-equal 32`  
`ip ip-prefix bb index 20 permit 10.1.0.0 16 less-equal 32`  
Case2:路由10.1.0.0/16被Permit,其他路由被Deny。

## 路由策略工具

### 策略工具1：Filter-Policy

Filter-Policy（过滤-策略）是一个很常用的路由信息过滤工具，能够对接收、发布、引入的路由进行过滤，可应用于IS-IS、OSPF、BGP等协议

![](assets/datacom-hcip-12/image-013-eec64abdf6.png)  
如图所示，R1、R2、R3之间运行BGP路由协议，路由在各个设备之间传递，当需要根据实际需求过滤某些路由信息的时候可以使用Filter-Policy实现。

#### Filter-Policy在距离矢量路由协议中的应用

在距离矢量路由协议中，设备之间传递的是路由信息，如果需要对这种路由信息进行某种过滤，可以使用Filter-Policy实现，出方向和入方向的生效位置如图所示。  
![](assets/datacom-hcip-12/image-014-7e3c53af31.png)

在链路状态路由协议中，各路由设备之间传递的是LSA信息，然后设备根据LSA汇总成的LSDB信息计算出路由表。但是Filter-Policy只能过滤路由信息，无法过滤LSA。  
![](assets/datacom-hcip-12/image-015-9247209443.png)

#### Filter-Policy的基础配置命令

1. 在OSPF中的应用  
   `[Huawei-ospf-100] filter-policy { acl-number | acl-name acl-name | ip-prefix ip-prefix-name | route-policy route-policy-name[ secondary ] } import`  
   按照过滤策略,设置OSPF对接收的路由进行过滤。  
   `[Huawei-ospf-100] filter-policy { acl-number | acl-name acl-name | ip-prefix ip-prefix-name | route-policy route-policy-name } export [ protocol [ process-id ] ]`  
   按照过滤策略,设置对引入的路由在向外发布时进行过滤。
2. 在IS-IS中的应用

```
[Huawei-isis-1] filter-policy { acl-number | acl-name acl-name | ip-prefix ip-prefix-name | route-policy route-policy-
name } import
```

配置IS-IS路由加入IP路由表时的过滤策略。

```
[Huawei-isis-1] filter-policy { acl-number | acl-name acl-name | ip-prefix ip-prefix-name | route-policy route-policy-
name } export [ protocol [ process-id ] ]
```

配置IS-IS对已引入的路由在向外发布时进行过滤的过滤策略。  
3. 在BGP中的应用  
`[Huawei-bgp-af-ipv4] filter-policy { acl-number | acl-name acl-name | ip-prefix ip-prefix-name } import`  
配置对接收的路由信息进行过滤。  
[`Huawei-bgp-af-ipv4] filter-policy { acl-number | acl-name acl-name | ip-prefix ip-prefix-name } export [ protocol [ process-id ] ]`  
配置对发布的路由进行过滤,只有通过过滤的路由才被BGP发布。  
`[Huawei-bgp-af-ipv4] peer { group-name | ipv4-address } filter-policy { acl-number | acl-name acl-name } { import | export }`  
配置向对等体(组)发布或从对等体(组)接收路由时的过滤策略。

#### OSPF中使用Filter-Policy

![](assets/datacom-hcip-12/image-016-ed044c7539.png)

#### IS-IS中使用Filter-Policy

![](assets/datacom-hcip-12/image-017-97d1283db2.png)

#### BGP中使用Filter-Policy

![](assets/datacom-hcip-12/image-018-c16495f269.png)

### 策略工具2：Route-Policy

Route-Policy是一个策略工具，用于过滤路由信息，以及为过滤后的路由信息设置路由属性。  
一个Route-Policy由一个或多个节点（Node）构成，每个节点都可以是一系列条件语句（匹配条件）以及执行语句（执行动作）的集合，这些集合按照编号从小到大的顺序排列。  
![](assets/datacom-hcip-12/image-019-1e094f0b01.png)

#### Route-Policy的组成

一个Route-Policy由一个或多个节点构成，每个节点包括多个if-match和apply子句。  
![](assets/datacom-hcip-12/image-020-e6fd577f85.png)

permit或deny：指定Route-Policy节点的匹配模式为允许或拒绝。  
node：指定Route-Policy的节点号。整数形式，取值范围是0～65535。  
if-match子句：定义该节点的匹配条件。  
apply子句：定义针对被匹配路由执行的操作。

#### Route-Policy的匹配顺序

路由策略使用不同的匹配条件和匹配模式选择路由和改变路由属性。

![](assets/datacom-hcip-12/image-021-f4d216a11d.png)

#### Route-Policy的基础配置命令

1. 创建Route-Policy  
   `[Huawei] route-policy route-policy-name { permit | deny } node node`  
   创建路由策略并进入Route-Policy视图。  
   2.(可选)配置if-match子句  
   `[Huawei-route-policy] if-match ?`  
   acl 匹配基本ACL  
   cost 匹配路由信息的cost  
   interface 匹配路由信息的出接口  
   ip-prefix 匹配前缀列表
2. （可选）配置apply子句  
   [Huawei-route-policy] apply ？  
   cost 设置路由的cost  
   cost-type {type-1 | type-2} 设置OSPF的开销类型  
   ip-address next-hop 设置IPv4路由信息的下一跳地址  
   preference 设置路由协议的优先级  
   tag 设置路由信息的标记域  
   ……

# 路由控制案例

## 对接收的路由进行过滤

R1 、 R2 、 R3 运 行 OSPF ， R1 将 192.168.1.0/24 、192.168.2.0/24、192.168.3.0/24和192.168.4.0/24宣告进OSPF。  
现在要求R2不能访问R1上192.168.1.0/24网段，但是R3可以正常访问。  
为实现该需求，可以在R2上对接收的路由使用FilterPolicy进行过滤。

![](assets/datacom-hcip-12/image-022-6754c38fd8.png)

R2的配置如下：

```
[R2] ip ip-prefix in index 10 permit 192.168.2.0 24
[R2] ip ip-prefix in index 10 permit 192.168.3.0 24
[R2] ip ip-prefix in index 10 permit 192.168.4.0 24
[R2] ospf
[R2-ospf-1] filter-policy ip-prefix in import
```

## 对发布的路由进行过滤

![](assets/datacom-hcip-12/image-023-e71e4b1c1e.png)  
R1、R2、R3运行OSPF，R1将直连网段192.168.1.0/24、192.168.2.0/24 、 192.168.3.0/24 和 192.168.4.0/24 引 入OSPF。  
现在要求R2、R3只能学习到192.168.1.0/24网段的路由，学习不到其他三个网段的路由。  
为实现该需求，可以在R1上使用Filter-Policy对引入的路由在发布时进行过滤。

```
R1的配置如下：
[R1] ip ip-prefix out index 10 permit 192.168.1.0 24
[R1] ospf
[R1-ospf-1] import-route direct
[R1-ospf-1] filter-policy ip-prefix out export
```

## 修改路由属性

R1、R2、R3运行OSPF，R1将直连网段192.168.1.0/24引入OSPF。  
现在要求 R2 、 R3 学到的 OSPF 路 由 192.168.1.0/24 为external-type 1路由（默认为external-type 2路由）。  
为实现该需求，可以在R1上使用Route-Policy在引入路由时修改外部路由的类型为external-type 1。

![](assets/datacom-hcip-12/image-024-511c263fac.png)

R1的配置如下：

```
[R1] ip ip-prefix external index 10 permit 192.168.1.0 24
[R1] route-policy RP permit node 10
[R1-route-policy] if-match ip-prefix external
[R1-route-policy] apply cost-type type-1
[R1-route-policy] quit
[R1] ospf
[R1-ospf-1] import-route direct route-policy RP
```

## 双点双向路由重发布

![](assets/datacom-hcip-12/image-025-59e4c85e2a.png)

在边界路由器上把两个路由域的路由相互引入，称之为双向路由重发布。  
两个路由域存在两个边界路由器，并且都执行双向路由重分发，此时称为双点双向路由重发布。  
双点双向路由重发布是一种经典的路由模型，因单点的双向路由重发布缺乏冗余性，一旦单点的边界路由器故障，那么两个路由域之间的通信可能就会出现问题，因此在大型网络部署中一般采用双点双向路由重发布。  
双点双向重路由发布虽然增强了网络的可靠性，但是容易引发：次优路径、路由环路等问题。

### 次优路径问题

![](assets/datacom-hcip-12/image-026-6da579b7e9.png)

以10.1.1.0/24为例：  
R1将直连路由10.1.1.0/24引入到OSPF中。  
R2、R3执行双向路由重发布，R2先将10.1.1.0/24重发布到IS-IS中，R3将会学习到来自R4的IS-IS路由。  
对R3而言，IS-IS路由（优先级15）优于OSPF外部路由（优先级150），因此优选来自R4的IS-IS路由。后续R3访问10.1.1.0/24网段的路径为：R3->R4->R2->R1，这是次优路径。

### 解决次优路径问题

![](assets/datacom-hcip-12/image-027-c1f4adbc8a.png)  
解决方案一：在R3的IS-IS进程内，通过Filter-Policy禁止来自R4的10.1.1.0/24路由加入本地路由表。  
在R3上执行以下操作：

```
[R3] acl 2001
[R3-acl-basic-2001] rule 5 deny source 10.1.1.0 0
[R3-acl-basic-2001] rule 10 permit
[R3] isis
[R3-isis-1] filter-policy 2001 import
```

![](assets/datacom-hcip-12/image-028-66a8b4ca5d.png)

解决方案二：R3通过ACL匹配10.1.1.0/24路由，在Route-Policy中调用该条ACL，将匹配这条ACL的路由的优先级设置为14（优于IS-IS）。在OSPF视图下使用preference ase命令调用RoutePolicy修改外部路由的优先级。  
在R3上执行以下操作：

```
[R3]acl 2000
[R3-acl-basic-2000] rule permit source 10.1.1.0 0
[R3-acl-basic-2000] quit
[R3]route-policy hcip permit node 10
[R3-route-policy] if-match acl 2000
[R3-route-policy] apply preference 14
[R3-route-policy] quit
[R3]ospf 1
[R3-ospf-1] preference ase route-policy hcip
```

### 路由环路问题

![](assets/datacom-hcip-12/image-029-75cb804e01.png)  
场景描述：

1. R1将直连路由10.1.1.0/24引入到OSPF中。
2. R1、R2、R3运行OSPF协议，10.1.1.0/24网段路由在全OSPF域内通告。
3. R2执行了双向路由重发布。
4. R2、R3、R4运行IS-IS协议， 10.1.1.0/24网段路由在全IS-IS域内通告。
5. R3执行了双向路由重发布。
6. 10.1.1.0/24网段路由再次被通告进OSPF域内，形成路由环路。

### 解决路由环路问题

![](assets/datacom-hcip-12/image-030-d8fbaefb1f.png)

解决方案一：在R3的OSPF中引入IS-IS路由时，通过RoutePolicy过滤掉10.1.1.0/24路由。  
在R3上执行以下操作：

```
[R3] acl 2001
[R3-acl-basic-2001] rule 5 deny source 10.1.1.0 0
[R3-acl-basic-2001] rule 10 permit
[R3] route-policy RP permit node 10
[R3-route-policy] if-match 2001
[R3-route-policy] quit
[R3] ospf
[R3-ospf-1] import-route isis 1 route-policy RP
```

![](assets/datacom-hcip-12/image-031-746a31a7b9.png)  
解决方案二：使用Tag实现有选择性地路由引入，在R2上将路由10.1.1.0/24从OSPF引入到IS-IS中时打上Tag 200，在R3上将IS-IS引入到OSPF中时，过滤携带Tag 200的路由。  
在R2上执行如下操作：

```
[R2]acl 2000
[R2-acl-basic-2000]rule permit source 10.1.1.0 0
[R2-acl-basic-2000]quit
[R2]route-policy hcip permit node 10
[R2-route-policy]if-match acl 2000
[R2-route-policy]apply tag 200
[R2-route-policy]quit
[R2]isis 1
[R2-isis-1]import-route ospf route-policy hcip
```

在R3上执行如下操作：

```
[R3]route-policy hcip deny node 10
[R3-route-policy]if-match tag 200
[R3-route-policy]quit
[R3]route-policy hcip permit node 20
[R3]ospf 1
[R3-ospf-1]import-route isis route-policy hcip
```

> 在路由重发布的实际应用中，通过IP前缀进行路由匹配固然可行，但当网络规模较大时，配置工作量较大；通过Tag进行路由匹配可以极大简化配置工作量。
