# Datacom-HCIP-15 BGP路由反射器

目录

- [中转AS中的IBGP问题](#中转as中的ibgp问题)
- [路由反射器角色](#路由反射器角色)
- [路由反射规则](#路由反射规则)
- [反射规则示例](#反射规则示例)
- [RR场景下的路由防环](#rr场景下的路由防环)
- [Originator ID](#originator-id)
- [路由反射簇 (Cluster)](#路由反射簇-cluster)
- [Cluster_List](#cluster_list)
- [RR应用举例](#rr应用举例)
- [配置介绍](#配置介绍)
- [配置案例](#配置案例)

  
IBGP水平分割规则用于防止AS内部产生环路，在很大程度上杜绝了IBGP路由产生环路的可能性，但是同时也带来了新的问题：BGP路由在AS内部只能传递一跳，如果建立IBGP对等体全互联模型又会加重设备的负担。  
本文将会介绍路由反射器的相关知识。

# 中转AS中的IBGP问题

![](assets/datacom-hcip-15/image-001-38a371d258.png)  
由于水平分割的原因，为了保证中转AS200所有的BGP路由器都能学习到完整的BGP路由，就必须在AS内实现IBGP全互联。然而实现IBGP全互联存在诸多短板：  
路由器需维护大量的TCP及BGP连接，尤其在路由器数量较多时；  
AS内BGP网络的可扩展性较差。  
为此可以采用路由反射器技术。

# 路由反射器角色

![](assets/datacom-hcip-15/image-002-66f478223c.png)  
引入路由反射器之后存在两种角色：  
RR（Route Reflector）：路由反射器  
Client：RR客户端  
RR会将学习的路由反射出去，从而使得IBGP路由  
在AS内传播无需建立IBGP全互联。  
将一台BGP路由器指定为RR的同时，还需要指定其Client。至于Client本身，无需做任何配置，它并不知晓网络中存在RR。

# 路由反射规则

RR在接收BGP路由时：  
如果路由反射器从自己的非客户对等体学习到一条IBGP路由，则它会将该路由反射给所有客户  
如果路由反射器从自己的客户学习到一条IBGP路由，则它会将该路由反射给所有非客户，以及除了该客户之外的其他所有客户  
如果路由学习自EBGP对等体，则发送给所有客户、非客户IBGP对等体。  

简单记忆： 默认逢人就传，但有两类情况不传：①路由学自谁，就不再传回给谁（基础split-horizon，所有场景通用）；②如果这条路由学自非客户，那也不会传给其他任何非客户（这才是"非非不传"这条RR专属规则）
“非非不传”

# 反射规则示例

![](assets/datacom-hcip-15/image-003-6281a42060.png)  
![](assets/datacom-hcip-15/image-004-84432f496a.png)  
注意此处“反射”和“发送”的区别。“发送”指的是传统情况下（相当于RR不存在的场景下）的BGP路由传递行为，而“反射”指的是遵循路由反射规则的情况下，RR执行的路由传递动作，被反射出去的路由会被RR插入特殊的路径属性。

# RR场景下的路由防环

![](assets/datacom-hcip-15/image-005-c09a997f65.png)  
RR的设定使得IBGP水平分割原则失效，这就可能导致环路的产生，为此RR会为BGP路由添加两个特殊的路径属性来避免出现环路：  
Originator_ID  
Cluster_List  
Originator_ID、Cluster_List属性都属于可选过渡类型。

# Originator ID

R3收到来自R2的BGP路由10.0.2.0/24，在反射给R1时会添加上Originator_ID：10.0.2.2，R1收到之后再次反射给其客户端R2时携带Originator_ID属性，R2收到之后查看Originator_ID属性值存在自身的Router ID，忽略该路由更新。  
RR将一条BGP路由进行反射时会在反射出去的路由中增加Originator_ID，其值为本地AS中通告该路由的BGP路由器Router ID。  
若AS内存在多个RR，则Originator_ID属性由第一个RR创建，并且不被后续的RR（若有）所更改。  
当BGP路由器收到一条携带Originator_ID属性的IBGP路由，并且Originator_ID属性值与自身的Router ID相同，则它会忽略关于该条路由的更新。

# 路由反射簇 (Cluster)

![](assets/datacom-hcip-15/image-006-4f01eb5b29.png)  
路由反射簇包括反射器RR及其Client。一个AS内允许存在多个路由反射簇（如下图）。  
每一个簇都有唯一的簇ID（Cluster_ID，缺省时为RR的BGP Router ID ）。  
当一条路由被反射器反射后，该RR（该簇）的Cluster_ID就会被添加至路由的Cluster_list属性中。  
当RR收到一条携带Cluster_list属性的BGP路由，且该属性值中包含该簇的Cluster_ID时，RR认为该条路由存在环路，因此将忽略关于该条路由的更新。

# Cluster_List

![](assets/datacom-hcip-15/image-007-aa891085e8.png)  
R2发送给R1的路由，经过R1反射给R3时除了添加Originator_ID之外还会添加Cluster_List：10.0.1.1。R3再次反射给R4时， Cluster_List值为：10.0.3.3 10.0.1.1，R4再次反射给R1时Cluster_List值为：10.0.4.410.0.3.3 10.0.1.1。  
当R4将路由反射给R1时，R1发现Cluster_List包含了自身Cluster_ID，判断存在环路，从而忽略该路由更新。

R2 是普通 client,把路由发给 R1。R1 是 RR,cluster 是 10.0.1.1,它反射给 R3 时打上 Originator_ID=10.0.2.2(记录这条路由最初是 R2 发出来的),同时打上 Cluster_List:10.0.1.1(记录路由经过了我这个 cluster)。R3 也是 RR,cluster 是 10.0.3.3,它再反射给 R4 时,Originator_ID 不变还是 10.0.2.2,但 Cluster_List 前面追加自己的 cluster ID,变成 10.0.3.3 10.0.1.1。R4 同理,再往下反射时会变成 10.0.4.4 10.0.3.3 10.0.1.1,然后这条路由沿着 R4→R1 这条物理链路又送回到了 R1。

关键点来了:这条路由回到 R1 手上时,Originator_ID 始终是 10.0.2.2,也就是 R2 的 router-id,从头到尾没变过。如果 R1 只靠 Originator_ID 判环,它检查的是"这条路由的 Originator_ID 是不是等于我自己的 router-id(10.0.1.1)",答案永远是否,因为 R1 根本不是这条路由的始发者,R2 才是。所以单靠 Originator_ID,R1 完全发现不了这是一条绕了一圈又回到自己手里的路由,环路会一直转下去。

真正救场的是 Cluster_List。R1 拿到这条从 R4 反射回来的路由时,Cluster_List 里已经明明白白写着 10.0.1.1(R1 自己的 cluster ID),因为它之前反射给 R3 的时候就把这个值加进去了。R1 一看自己的 cluster ID 已经在列表里,立刻判断"这条路由已经经过我这个 cluster 了,是环路",于是丢弃,不再继续反射给 R4 之外的邻居。

所以两者分工是这样的:

Originator_ID 保护的是"始发路由的那台 client 自己",防的是路由绕一圈又发回给最初宣告它的那台设备(R2)。这是单值比较,查一次就够,专门堵住"回到出发点"这一种情况。

Cluster_List 保护的是"反射路径上经过的每一个 cluster",因为反射域里可能有多个 RR(多个 cluster)彼此级联或者形成环状拓扑,路由完全可能不回到 R2,而是在 R1、R3、R4 这几个 RR 之间打转。这种情况下 Originator_ID 值一直不变、抓不到问题,必须靠 Cluster_List 这种类似 AS_Path 的路径记录机制,让每台 RR 都能查"这条路由是不是已经进过我这个 cluster",才能在多 RR 拓扑里彻底堵死环路

# RR应用举例

![](assets/datacom-hcip-15/image-008-fae82312e1.png)  
R1向BGP发布了10.0.1.0/24路由，R2会从R1学习到该路由并且将其通告给R3，但是R3从R2学习到的这条IBGP路由由于水平分割规则的存在故而不能够再被通告给R4及R5，为此可以将R3设置为RR，R4、R5作为其客户端，这样R4、R5即可正常学习到BGP路由10.0.1.0/24。

# 配置介绍

1. 配置路由反射器及其客户端  
   `[Huawei-bgp] peer {group-name | ipv4-address } reflect-client`  
   缺省情况下,BGP未配置路由反射器及其客户。
2. 配置路由反射器的集群ID  
   `[Huawei-bgp] reflector cluster-id cluster-id`  
   缺省情况下,每个路由反射器使用自己的Router ID作为集群ID。

# 配置案例

![](assets/datacom-hcip-15/image-009-5b1ca71af7.png)  
所有设备Loopback0地址为10.0.x.x/32，其中x为设备编号，所有设备都使用Loopback0地址作为BGP Router ID。  
R1、R2、R3属于AS100，AS100内运行OSPF，将所有直连接口宣告进OSPF。  
AS100内使用环回口作为发送IBGP报文的源接口，R2作为路由反射器，R3为其客户端。  
R4属于AS200，与R3使用互联接口地址建立EBGP对等体，R4将10.4.4.0/24宣告进BGP。  
R1的配置如下:

```
[R1] bgp 100
[R1-bgp] router-id 10.0.1.1
[R1-bgp] peer 10.0.2.2 as-number 100
[R1-bgp] peer 10.0.2.2 connect-interface LoopBack0
```

R2的配置如下:

```
[R2] bgp 100
[R2-bgp] router-id 10.0.2.2
[R2-bgp] peer 10.0.1.1 as-number 100
[R2-bgp] peer 10.0.1.1 connect-interface LoopBack0
[R2-bgp] peer 10.0.3.3 as-number 100
[R2-bgp] peer 10.0.3.3 connect-interface LoopBack0
[R2-bgp] peer 10.0.3.3 reflect-client
```

R3的配置如下:

```
[R3] bgp 100
[R3-bgp] router-id 10.0.3.3
[R3-bgp] peer 10.0.2.2 as-number 100
[R3-bgp] peer 10.0.2.2 connect-interface LoopBack0
[R3-bgp] peer 10.0.34.4 as-number 200
```

R4的配置如下:

```
[R4] bgp 200
[R4-bgp] router-id 10.0.4.4
[R4-bgp] peer 10.0.34.3 as-number 100
[R4-bgp] network 10.4.4.0 24
```

分别在R3、R1查看BGP路由10.4.4.0/24。

```
[R3-bgp]display bgp routing-table 10.4.4.0 24
BGP local router ID : 10.0.3.3
Local AS number : 100
Paths: 1 available, 1 best, 1 select
BGP routing table entry information of 10.4.4.0/24:
From: 10.0.34.4 (10.0.4.4)
Route Duration: 00h04m36s
Direct Out-interface: GigabitEthernet0/0/1
Original nexthop: 10.0.34.4
Qos information : 0x0
AS-path 200, origin igp, MED 0, pref-val 0, valid, external, best,
select, active, pre 255
Advertised to such 1 peers:
 10.0.2.2
```

```
[R1]display bgp routing-table 10.4.4.0 24
 ……….
BGP routing table entry information of 10.4.4.0/24:
From: 10.0.2.2 (10.0.2.2) #来自R2
Route Duration: 00h00m19s
Relay IP Nexthop: 10.0.12.2
Relay IP Out-Interface: GigabitEthernet0/0/0
Original nexthop: 10.0.34.4 #下一跳地址未改变
Qos information : 0x0
AS-path 200, origin igp, MED 0, localpref 100, pref-val 0, valid,
internal, best, select, active, pre 255, IGP cost 3
Originator: 10.0.3.3 #路由来自10.0.3.3
Cluster list: 10.0.2.2 #Cluster_ID为R2的Router ID
Not advertised to any peer yet
```
